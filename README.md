# Bot de Clima no Telegram com n8n

Este projeto entrega um workflow no **n8n** que recebe uma mensagem no **Telegram** com o formato `Cidade,UF`, consulta a **OpenWeather API** e responde com a temperatura atual da cidade em uma mensagem curta e amigável.

Exemplo de resposta:

```text
🌤️ A temperatura em Belo Horizonte é de 25°C.
```

Em caso de erro:

```text
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
```

## Arquivos do projeto

- `workflow-chatbot-telegram.json` — workflow exportado do n8n
- `README.md` — documentação de uso

## Requisitos

- n8n instalado localmente, via Docker ou em ambiente hospedado
- Bot do Telegram criado com o **BotFather**
- Conta na OpenWeather com uma chave de API válida

## Variáveis esperadas

Este projeto foi preparado para **não incluir segredos no repositório**.

Você deve configurar:

- `OPENWEATHER_API_KEY`
- `TELEGRAM_BOT_TOKEN`

## Como importar o workflow no n8n

1. Abra o n8n.
2. Clique em **Import from File**.
3. Selecione o arquivo `workflow-chatbot-telegram.json`.
4. Após importar, revise os nós e salve o workflow.

## Como configurar as credenciais

### 1) Telegram

1. No Telegram, crie o bot com o **@BotFather**.
2. Copie o token gerado.
3. No n8n, crie uma credencial do tipo **Telegram API**.
4. Cole o token do bot nessa credencial.
5. Associe essa credencial aos nós:
   - `Telegram Trigger`
   - `Telegram Success`
   - `Telegram Error`

> Observação: no JSON exportado não há token real embutido.

### 2) OpenWeather

A chave da OpenWeather é inserida no nó HTTP:

## Como o workflow funciona

1. **Telegram Trigger** recebe a mensagem enviada ao bot.
2. **Set Queue** captura o texto e cria a variável `queue`.
   - remove espaços extras
   - converte para minúsculas
   - remove acentos
3. **OpenWeather** chama o endpoint:

```text
https://api.openweathermap.org/data/2.5/weather
```

Parâmetros enviados:

- `q={{$json.queue}}`
- `queue={{$json.queue}}`
- `units=metric`
- `lang=pt_br`
- `appid={{$env.OPENWEATHER_API_KEY}}`

> Nota importante: a OpenWeather usa oficialmente o parâmetro `q`. O campo `queue` foi mantido também no workflow para aderir ao enunciado do desafio, mas quem efetivamente realiza a busca é o `q`.

4. **IF Success** valida:
   - `statusCode = 200`
   - presença de `body.main.temp`
   - presença de `body.name`
5. Em caso de sucesso, o nó **Format Success Message** monta a mensagem final.
6. Em caso de erro, o nó **Set Error Message** envia a mensagem padrão de falha.

## Como executar

1. Ative o workflow no n8n.
2. Abra o seu bot no Telegram.
3. Envie uma cidade no formato:

```text
São Paulo,SP
```

ou

```text
Recife,PE
```

ou

```text
Salvador,BA
```

4. O bot responderá com a temperatura atual.

## Testes recomendados

Teste com pelo menos 3 cidades reais:

- `São Paulo,SP`
- `Recife,PE`
- `Belo Horizonte,MG`

Teste de erro:

- `CidadeInexistente,ZZ`

Resultado esperado:

```text
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
```
