<h1 align="center">📨📬 Atividade individual 2: Mensageria <br>
Infraestrutura de Software · ADS · CESAR School · 2026.2</h1>

**Discente:** Lucas Paguetti Pereira  
**Docente:** Raoni Monteiro de Oliveira
**Entrega:** 01/12/2026, 19h15  
**Caminho escolhido:** A (ElasticMQ local em Docker, sem conta na AWS).  
**Vídeo:** <a href="https://youtu.be/vUE00Px_CaE"><img src="https://img.shields.io/badge/-Youtube-111827?style=flat-square&logo=youtube&logoColor=red" alt="Vídeo da atividade 2 no YouTube"/></a>

**Contexto dentro do Rota Vital 🩸**: Um produtor publica pedidos de guia de transporte do Rota Vital em uma fila compatível com o Amazon SQS, e os
consumidores retiram, processam e confirmam. Serve para observar que a mensagem só sai da fila com a confirmação,
que vários consumidores dividem o trabalho, que a fila padrão entrega pelo menos uma vez e que uma falha faz a
mensagem voltar depois do visibility timeout.

<h2 align="center" id="tecnologias"> ⛏️💻 Tecnologias Utilizadas: <br>
<img src="https://img.shields.io/badge/Stack-111827?style=flat&logo=python&logoColor=3776AB" height="22"/>
</h2>
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/9a/Visual_Studio_Code_1.35_icon.svg" width="32" height="32" alt="VS Code"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/amazonwebservices/amazonwebservices-plain-wordmark.svg" width="32" height="32" alt="AWS"/> <br>
  <img src="https://img.shields.io/badge/-Python_3.12.14-111827?style=flat-square&logo=python&logoColor=3776AB"/>
  <img src="https://img.shields.io/badge/-boto3_1.43.126-111827?style=flat-square&logo=python&logoColor=FF9900"/>
  <img src="https://img.shields.io/badge/-ElasticMQ_1.7.1-111827?style=flat-square"/>
  <img src="https://img.shields.io/badge/-API_do_Amazon_SQS-111827?style=flat-square"/>
  <img src="https://img.shields.io/badge/-AWS_CLI_2.37.0-111827?style=flat-square"/> <br>
  <img src="https://img.shields.io/badge/-Docker_Engine_29.7.2-111827?style=flat-square&logo=docker&logoColor=2496ED"/>
  <img src="https://img.shields.io/badge/-macOS_(Apple_Silicon)-111827?style=flat-square&logo=apple&logoColor=white"/>
  <img src="https://img.shields.io/badge/-arm64-111827?style=flat-square&logo=arm&logoColor=0091BD"/> <br>
  <img src="https://img.shields.io/badge/-JSON-111827?style=flat-square&logo=json&logoColor=white"/>
  <img src="https://img.shields.io/badge/-Zsh-111827?style=flat-square&logo=zsh&logoColor=F15A24"/>
  <img src="https://img.shields.io/badge/-Terminal_do_macOS-111827?style=flat-square&logo=apple&logoColor=white"/> <br>
  <img src="https://img.shields.io/badge/-Git-111827?style=flat-square&logo=git&logoColor=F05032"/>
  <img src="https://img.shields.io/badge/-GitHub-111827?style=flat-square&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/-GitHub_Desktop-111827?style=flat-square&logo=github&logoColor=purple"/> 
  <img src="https://img.shields.io/badge/-Youtube-111827?style=flat-square&logo=youtube&logoColor=red"/> <br>
</p>

A fila roda na imagem Docker `softwaremill/elasticmq-native`.

<h2 align="center" id="estrutura"> 📁 Estrutura do Projeto: <br>
<img src="https://img.shields.io/badge/-Arquivos-111827?style=flat&logo=files&logoColor=white" height="22"/>
</h2>

```text
atividade2-mensageria/
├── produtor.py           # envia 20 pedidos válidos e 1 sem requisicaoId
├── consumidor.py         # recebe, processa e só então apaga
├── dlq-atributos.json    # visibility de 5 s e RedrivePolicy da fila com DLQ
├── requirements.txt      # boto3
├── evidencias/           # log .txt de cada passo, a imagem .png com as janelas do terminal e as imagens do vídeo
│   └── video/            # quadros com as janelas T1 a T4 e o log da execução de 15/11/2026
└── README.md
```

`consumidor.py` e `produtor.py` são os do enunciado, com uma única mudança: o nome da fila pode vir da variável de
ambiente `FILA`, para rodar o experimento da DLQ. Sem a variável, o nome continua sendo `guias`.

<h2 align="center" id="contexto"> 🩸 Contexto no Rota Vital: <br>
<img src="https://img.shields.io/badge/-Projeto_do_grupo-111827?style=flat&logo=openjdk&logoColor=red" height="22"/>
</h2>

Dentro do Rota Vital, o hospital pede hemocomponentes pela tela de requisição. É esse pedido que o `produtor.py` simula,
com `requisicaoId` e `hospital`.

<p align="center">
  <img src="evidencias/08-fechamento-rotavital.png" width="800" alt="Tela de requisição de hemocomponente do Rota Vital, com hemocomponente, tipo sanguíneo, ala de destino, quantidade e nível de urgência"/><br>
  <sub>Tela de requisição de hemocomponente do Rota Vital.</sub>
</p>

No domínio do projeto (commit `c5f5ae3`), cada `Hospital` guarda as requisições em `FilaRequisicoesHospitalares`,
uma fila em memória: um `ArrayDeque` (linha 15), em que `retirarProxima` usa `poll()` (linha 30). O `poll()` tira a
requisição da fila no momento em que ela é lida, antes de qualquer processamento, e tudo some se o processo cair.
Nesta atividade, a fila fica fora do processo, no ElasticMQ, e a mensagem só sai quando o consumidor chama
`delete_message`, depois de processar.

<p align="center">
  <img src="evidencias/00-rotavital-arraydeque.png" width="800" alt="FilaRequisicoesHospitalares.java do Rota Vital, com new ArrayDeque na linha 15 e poll na linha 30 em destaque"/><br>
  <sub><code>FilaRequisicoesHospitalares.java</code>: <code>new ArrayDeque</code> na linha 15 e <code>poll()</code> na linha 30.</sub>
</p>

<h2 align="center" id="como-funciona"> 🧭 Como Funciona: <br>
<img src="https://img.shields.io/badge/-Fluxo_Mermaid-111827?style=flat&logo=mermaid&logoColor=FF3670" height="22"/>
</h2>

```mermaid
flowchart LR
    P["produtor.py<br/>20 pedidos + 1 sem requisicaoId"] -- "send_message" --> Q[("fila guias<br/>ElasticMQ · porta 9324")]
    Q -- "receive_message" --> A["consumidor.py A"]
    Q -- "receive_message" --> B["consumidor.py B"]
    A -- "processou: delete_message" --> Q
    B -.->|"falhou: sem delete, volta em 15 s"| Q
```

O produtor publica 21 mensagens na fila `guias`: 20 pedidos válidos, de R-001 a R-020 (linha 8), e um sem
`requisicaoId` (linha 11), que falha de propósito.

<p align="center">
  <img src="evidencias/03-codigo-produtor.png" width="800" alt="produtor.py com o laço dos 20 pedidos na linha 8 e a mensagem sem requisicaoId na linha 11 em destaque"/><br>
  <sub><code>produtor.py</code>: o laço dos 20 pedidos (linha 8) e a mensagem inválida (linha 11).</sub>
</p>

Cada consumidor fica em um laço que faz três coisas:

1. Pede até 10 mensagens com `receive_message` e espera até 10 segundos por elas (`WaitTimeSeconds=10`, o long
   polling), nas linhas 14 e 15.
2. Para cada mensagem, chama `processar` (linha 20), que imprime a guia ou lança erro se faltar `requisicaoId`.
3. Só depois de processar chama `delete_message` (linha 21). Se der erro, a mensagem não é apagada e volta a ficar visível quando acaba o visibility timeout (15 segundos na fila `guias`).

<p align="center">
  <img src="evidencias/02-codigo-consumidor.png" width="800" alt="consumidor.py com processar na linha 20 e delete_message na linha 21 em destaque"/><br>
  <sub><code>consumidor.py</code>: <code>processar</code> (linha 20) vem antes de <code>delete_message</code> (linha 21).</sub>
</p>

No experimento opcional, a fila `guias-com-dlq` tem uma `RedrivePolicy` ([`dlq-atributos.json`](dlq-atributos.json)):
depois de 3 recebimentos sem sucesso, a mensagem vai para a `guias-dlq`.

<h2 align="center" id="como-rodar"> 🚀 Como Rodar: <br>
<img src="https://img.shields.io/badge/-Passo_a_passo-111827?style=flat&logo=zsh&logoColor=F15A24" height="22"/>
</h2>

**Pré-requisitos**: Docker aberto, AWS CLI v2 e Python 3.12 instalados.

Tudo roda no Terminal do macOS (zsh), em quatro janelas, uma para cada papel. Abra cada janela com ⌘N (ou uma aba com ⌘T). As imagens de [Resultados](#resultados) usam os mesmos nomes.

| Terminal/Janela | Papel | O que roda? |
| --- | --- | --- |
| **T1 · fila** | ElasticMQ | `docker run`, que fica mostrando o log do servidor |
| **T2 · comandos** | AWS CLI e produtor | `aws sqs ...` e `python produtor.py` |
| **T3 · consumidor** | consumidor A | `python consumidor.py` |
| **T4 · consumidor** | consumidor B | `python consumidor.py` |

**T1 · fila: subir o ElasticMQ.**

```zsh
docker run --rm -p 9324:9324 softwaremill/elasticmq-native
```

**T2 · comandos: criar a fila e o ambiente Python.** As credenciais são falsas: o ElasticMQ aceita qualquer valor, mas a CLI exige que existam.

```zsh
cd atividade2-mensageria
export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 \
    --endpoint-url http://localhost:9324
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

<details>
<summary>📸 Ver T1 e T2 com a fila no ar</summary>
<br>
<p align="center">
  <img src="evidencias/01-fila-no-ar.png" width="800" alt="T1 com o ElasticMQ iniciado e T2 com a fila guias criada e VisibilityTimeout 15"/><br>
  <sub>T1 com o ElasticMQ no ar; T2 com a fila <code>guias</code> criada e <code>VisibilityTimeout</code> de 15 s.</sub>
</p>
</details>

**T3 · consumidor: um consumidor.** Suba só depois do `create-queue`: o `consumidor.py` chama `get_queue_url` assim
que inicia e falha se a fila ainda não existir. O consumidor já traz as credenciais falsas no código, então aqui não
precisa do `export`.

```zsh
cd atividade2-mensageria
source .venv/bin/activate
python consumidor.py
```

**T2 · comandos: publicar os pedidos.**

```zsh
python produtor.py
```

**T3 e T4 · consumidores: dois consumidores.** Pare o T3 com Ctrl+C, limpe a fila no T2 (abaixo), espere 10
segundos, suba o consumidor no T3 e no T4 com os mesmos comandos e rode o produtor de novo no T2.

**Entre uma rodada e outra,** limpe a fila no T2 e espere pelo menos 10 segundos antes de subir os consumidores:

```zsh
aws sqs purge-queue --queue-url http://localhost:9324/000000000000/guias \
    --endpoint-url http://localhost:9324
```

São dois motivos, os dois vistos na prática. Sem o `purge`, a mensagem inválida da rodada anterior continua
circulando. Sem a espera, o `receive_message` do consumidor que foi parado continua aberto no servidor por até 10
segundos (o `WaitTimeSeconds`), e a fila pode entregar mensagens a esse consumidor que já não existe. Elas não se
perdem, mas só voltam depois do visibility timeout.

**Opcional: DLQ.** Pare os consumidores com Ctrl+C. No T2, crie as duas filas:

```zsh
aws sqs create-queue --queue-name guias-dlq --endpoint-url http://localhost:9324
aws sqs create-queue --queue-name guias-com-dlq --attributes file://dlq-atributos.json \
    --endpoint-url http://localhost:9324
```

No T3, suba o consumidor na fila com DLQ:

```zsh
FILA=guias-com-dlq python consumidor.py
```

No T2, rode o produtor na mesma fila:

```zsh
FILA=guias-com-dlq python produtor.py
```

<h2 align="center" id="resultados"> 📊 Resultados: <br>
<img src="https://img.shields.io/badge/-Medi%C3%A7%C3%B5es-111827?style=flat&logo=docker&logoColor=2496ED" height="22"/>
</h2>

Tudo abaixo vem dos arquivos em [`evidencias/`](evidencias/). Cada imagem mostra a saída do log `.txt` de mesmo nome em janelas no estilo do Terminal do macOS, com os nomes de [Como Rodar](#como-rodar) (T1 a T4). As imagens foram geradas a partir dos logs e não são capturas de tela, mas eu gravei tudo via terminal ao vivo no screencast - de modo semelhante; clique em uma delas para ver em tamanho real.

### 1️⃣ Um consumidor

O produtor enviou 21 mensagens: 20 pedidos válidos (R-001 a R-020) e um sem `requisicaoId`. O consumidor gerou as 20
guias em cerca de 40 ms (de 20:00:41.013 a 20:00:41.049), apagando cada mensagem depois de processar. A inválida
falhou no `processar`, não foi apagada e reapareceu a cada 15 segundos:

| Horário | `ApproximateReceiveCount` |
| --- | --- |
| 20:00:41 | 1 |
| 20:00:56 | 2 |
| 20:01:11 | 3 |
| 20:01:26 | 4 |

Três segundos depois do envio, a fila mostrava `ApproximateNumberOfMessages: 0` e
`ApproximateNumberOfMessagesNotVisible: 1`: a mensagem inválida continuava na fila, só que invisível.

<p align="center">
  <img src="evidencias/02-um-consumidor.png" width="800" alt="T2 com o produtor e a fila mostrando uma mensagem invisível; T3 com 20 guias geradas e a mensagem inválida voltando a cada 15 segundos com ApproximateReceiveCount de 1 a 4"/><br>
  <sub>No T2, a inválida aparece como <code>NotVisible: 1</code>. No T3, as 20 guias saem de uma vez e a inválida volta às 20:00:41, 20:00:56, 20:01:11 e 20:01:26.</sub>
</p>

### 2️⃣ Dois consumidores

Rodei o produtor três vezes com dois consumidores no ar, limpando a fila e esperando 11 segundos entre as rodadas.

| Rodada | Consumidor A | Consumidor B |
| --- | --- | --- |
| 1 | 10 guias (R-001, R-003, R-005...) | 10 guias (R-002, R-004, R-006...) |
| 2 | 10 guias (ímpares) | 10 guias (pares) |
| 3 | 10 guias (pares) | 10 guias (ímpares) |

Na rodada 1, a saída dos dois consumidores, intercalada pelo horário, mostra os dois trabalhando ao mesmo tempo, cada
um em ordem crescente: a R-001 e a R-002 saíram com 2 ms de diferença, uma em cada consumidor. Nas rodadas 2 e 3 o
log traz só a contagem de cada consumidor.

<p align="center">
  <img src="evidencias/03-dois-consumidores.png" width="800" alt="T2 com as três rodadas do produtor e a contagem por consumidor; T3 com as guias ímpares e T4 com as pares da rodada 1"/><br>
  <sub>No T2, as três rodadas com 10 guias para cada consumidor. No T3 e no T4, a rodada 1: ímpares em um, pares no outro, no mesmo instante.</sub>
</p>

### 3️⃣ Consumidor que cai

Matei um dos consumidores com `kill -9` às 20:03:05 e rodei o produtor logo em seguida. O `receive_message` dele
ainda estava aberto no servidor, então a fila entregou a R-001 a um consumidor que já não existia. O consumidor que
continuou vivo processou da R-002 à R-020 às 20:03:07, e a R-001 voltou sozinha às 20:03:22, 15 segundos depois,
quando acabou o visibility timeout. No fim, 20 guias distintas foram geradas, e nenhuma se perdeu.

<p align="center">
  <img src="evidencias/04-consumidor-caiu-mensagem-voltou.png" width="800" alt="T3 com o consumidor morto por kill -9; T4 processando da R-002 à R-020 e a R-001 voltando depois do visibility timeout"/><br>
  <sub>O consumidor do T3 morreu com a R-001; no T4, ela volta 15 segundos depois, já fora de ordem.</sub>
</p>

### 4️⃣ DLQ (opcional)

Criei a `guias-dlq` e a `guias-com-dlq`, esta com `maxReceiveCount` 3. A mensagem inválida falhou três vezes
(20:03:41, 20:03:46 e 20:03:51) e foi para a `guias-dlq`, com a origem registrada em `DeadLetterQueueSourceArn`. As
20 guias válidas saíram normalmente e a fila de origem ficou vazia. Usei visibility timeout de 5 segundos nessa fila
só para encurtar a espera.

<details>
<summary>📸 Ver a evidência: mensagem inválida indo para a DLQ depois de 3 tentativas</summary>
<br>
<p align="center">
  <img src="evidencias/05-opcional-dlq.png" width="800" alt="T2 criando as filas com RedrivePolicy; T3 com três falhas; T2 com a fila de origem vazia e a mensagem na guias-dlq com DeadLetterQueueSourceArn"/><br>
  <sub>No T3, três falhas de 5 em 5 segundos. No T2, a fila de origem vazia e a mensagem na <code>guias-dlq</code>.</sub>
</p>
</details>

### 5️⃣ Execução com os quatro terminais (15/11/2026)

Em 15/11/2026 o roteiro rodou de novo, já com os quatro terminais de [Como Rodar](#como-rodar), para preparar o
vídeo. O log completo está em [`evidencias/video/execucao.txt`](evidencias/video/execucao.txt), e os quadros abaixo
foram gerados a partir dele. O resultado repetiu o de 06/11: o T3 ficou com as 10 guias pares e o T4 com as 10
ímpares, sem nenhuma repetida. A mensagem inválida voltou a cada 15 segundos, às 17:02:18 e 17:02:33 no T4 e às
17:02:48 no T3, o que mostra que qualquer consumidor pode receber a mensagem quando ela volta a ficar visível.

<p align="center">
  <img src="evidencias/video/01-fila-no-ar.png" width="800" alt="T1 com o ElasticMQ 1.7.1 iniciado e T2 com a fila guias criada e VisibilityTimeout 15"/><br>
  <sub>T1 com o ElasticMQ no ar; T2 com a fila <code>guias</code> criada e <code>VisibilityTimeout</code> de 15 s.</sub>
</p>

<p align="center">
  <img src="evidencias/video/04-dois-consumidores.png" width="800" alt="T3 com as guias pares, T4 com as ímpares e a primeira falha da inválida, T2 com o produtor"/><br>
  <sub>T3 com as pares, T4 com as ímpares e a primeira falha da inválida; no T2, o produtor.</sub>
</p>

<details>
<summary>📸 Ver a mensagem inválida voltando: contador 1, 2 e 3</summary>
<br>
<p align="center">
  <img src="evidencias/video/05-invalida-contador-1.png" width="800" alt="Contador 1: a inválida falha no T4 às 17:02:18 e o T2 mostra ApproximateNumberOfMessagesNotVisible 1"/><br>
  <sub>Contador 1: a inválida falha no T4 às 17:02:18, e no T2 a fila a conta como <code>NotVisible</code>.</sub>
</p>
<p align="center">
  <img src="evidencias/video/06-invalida-contador-2.png" width="800" alt="Contador 2: a inválida volta e falha de novo no T4 às 17:02:33"/><br>
  <sub>Contador 2: 15 segundos depois, ela volta e falha de novo no T4, às 17:02:33.</sub>
</p>
<p align="center">
  <img src="evidencias/video/07-invalida-contador-3.png" width="800" alt="Contador 3: a inválida volta e falha no T3 às 17:02:48"/><br>
  <sub>Contador 3: na terceira vez, às 17:02:48, quem a recebe é o T3.</sub>
</p>
</details>

<h2 align="center" id="respostas"> 💬 Respostas: <br>
<img src="https://img.shields.io/badge/-Perguntas_do_enunciado-111827?style=flat&logo=googlescholar&logoColor=4285F4" height="22"/>
</h2>

**1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?**

Porque apagar é a confirmação de que o trabalho terminou. Se o consumidor cair no meio, a mensagem continua na fila
e volta depois do visibility timeout, para outro consumidor tentar. Vi isso ao matar um consumidor: a R-001 ficou com
ele, não foi processada e voltou 15 segundos depois, e nenhuma guia se perdeu.

Se apagasse antes, uma falha entre apagar e processar perderia a mensagem para sempre: o hospital teria feito o
pedido, a guia nunca sairia e nada avisaria ninguém.

**2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz sobre ordem nas filas padrão?**

Dividiram-se quase por igual: 10 para cada um nas três rodadas, com um ficando com as ímpares e o outro com as
pares. Isso não é uma garantia, pois em um teste anterior, sem log guardado, deu 9 e 11. Cada consumidor recebeu as
suas mensagens em ordem crescente, e no conjunto a ordem ficou praticamente a de envio.

Mas a ordem não é garantida. No teste do consumidor que caiu, a R-001 foi processada depois da R-020. Além disso, o
ElasticMQ roda em um único processo local, enquanto o SQS real é distribuído. A documentação diz que, nas filas
padrão, "messages may occasionally arrive out of order" e que elas fazem "a best-effort attempt to maintain the
order in which messages are sent". Ou seja, tentam manter a ordem, sem prometer. Quem precisa de ordem usa fila FIFO.

**3. A fila padrão garante entrega pelo menos uma vez, e a mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como vocês o tornariam idempotente?**

Exige que processar a mesma mensagem duas vezes tenha o mesmo efeito de processar uma. No Rota Vital isso importa:
uma guia duplicada pode significar dois transportes para a mesma bolsa.

Eu usaria o `requisicaoId` como chave, porque ele identifica o pedido de verdade, e o `MessageId` muda se o produtor
reenviar. A tabela de guias teria `UNIQUE (requisicao_id)` e o consumidor faria
`INSERT ... ON CONFLICT (requisicao_id) DO NOTHING`. Na segunda entrega nada novo é criado, e o consumidor apaga a
mensagem normalmente. Deixaria essa regra no banco, e não em um `SELECT` antes do `INSERT`, porque dois consumidores
poderiam fazer o `SELECT` ao mesmo tempo e os dois achariam que a guia ainda não existe.

**4. Expliquem o visibility timeout com o que viram na mensagem inválida. Para que serve uma DLQ?**

Quando um consumidor recebe uma mensagem, ela não sai da fila: fica invisível para os outros durante o visibility
timeout, 15 segundos aqui. Se não for apagada nesse prazo, volta a ficar visível. A mensagem inválida mostrou isso:
o `processar` lança erro, o `delete_message` nunca roda, e ela voltou às 20:00:41, 20:00:56, 20:01:11 e 20:01:26,
com o `ApproximateReceiveCount` subindo de 1 a 4. Nesse meio-tempo a fila a contava como `NotVisible`.

O problema é que uma mensagem assim nunca vai dar certo e ficaria voltando sem parar. A DLQ é uma fila separada para
onde ela vai depois de um número máximo de tentativas, o `maxReceiveCount`. No meu teste, com 3, ela saiu da fila
principal depois da terceira falha. Assim ela para de gastar processamento e fica guardada para alguém investigar.

**5. No Rota Vital, qual a diferença entre o hospital chamar a emissão de guia diretamente (síncrono) e passar por uma fila (assíncrono)? O que se ganha e o que se perde?**

No síncrono, o hospital chama a emissão e espera: recebe a guia na hora, mas se o serviço estiver fora do ar ou
lento, o pedido falha ou trava junto.

Na fila, o hospital só publica o pedido e segue. Ganha-se desacoplamento (o pedido fica guardado mesmo com o serviço
fora do ar), absorção de picos, escala simples (basta subir mais consumidores, como fiz com dois) e nova tentativa
automática.

Perde-se a resposta imediata: o hospital recebe "pedido recebido", não a guia, e precisa consultar o status ou ser
avisado depois. O sistema também fica mais complexo, com fila, DLQ, monitoramento e consumidor idempotente. E uma
fila única não tem prioridade: no Rota Vital, um pedido de urgência `ALTA` esperaria atrás dos outros, então seria
preciso uma fila por nível de urgência. Para sangue, eu registraria o pedido de forma síncrona, para o hospital ter
a confirmação na hora, e faria a emissão da guia pela fila.

<h2 align="center" id="evidencias"> 🧾 Evidências: <br>
<img src="https://img.shields.io/badge/-Logs_e_imagens-111827?style=flat&logo=files&logoColor=white" height="22"/>
</h2>

| Arquivo | Janelas | O que mostra | Imagem |
| --- | --- | --- | :---: |
| [`01-fila-no-ar`](evidencias/01-fila-no-ar.txt) | T1, T2 | ElasticMQ no ar e fila criada com visibility timeout de 15 s | <a href="evidencias/01-fila-no-ar.png"><img src="evidencias/01-fila-no-ar.png" width="220" alt="T1 e T2: fila no ar"/></a> |
| [`02-um-consumidor`](evidencias/02-um-consumidor.txt) | T2, T3 | 20 guias e a mensagem inválida voltando a cada 15 s | <a href="evidencias/02-um-consumidor.png"><img src="evidencias/02-um-consumidor.png" width="220" alt="T2 e T3: um consumidor"/></a> |
| [`03-dois-consumidores`](evidencias/03-dois-consumidores.txt) | T2, T3, T4 | Divisão entre dois consumidores, em três rodadas | <a href="evidencias/03-dois-consumidores.png"><img src="evidencias/03-dois-consumidores.png" width="220" alt="T2, T3 e T4: dois consumidores"/></a> |
| [`04-consumidor-caiu-mensagem-voltou`](evidencias/04-consumidor-caiu-mensagem-voltou.txt) | T2, T3, T4 | Consumidor morto, mensagem preservada e fora de ordem | <a href="evidencias/04-consumidor-caiu-mensagem-voltou.png"><img src="evidencias/04-consumidor-caiu-mensagem-voltou.png" width="220" alt="T2, T3 e T4: consumidor que cai"/></a> |
| [`05-opcional-dlq`](evidencias/05-opcional-dlq.txt) | T2, T3 | Opcional: mensagem inválida indo para a DLQ | <a href="evidencias/05-opcional-dlq.png"><img src="evidencias/05-opcional-dlq.png" width="220" alt="T2 e T3: DLQ"/></a> |

Cada arquivo `.txt` traz o log da execução de 06/11/2026. Os logs foram capturados por um script que rodou os mesmos
comandos de [Como Rodar](#como-rodar); a divisão em T1 a T4 nas imagens segue essa seção. O horário no início das
linhas das saídas do consumidor foi acrescentado pelo script de captura, e não pelo `consumidor.py`. Nas imagens,
as linhas que começam com `#` são anotações do log (rodada, contagem por PID, `kill -9`), e não saída de comando.
O `.png` de mesmo nome é uma imagem gerada a partir desse log, para leitura rápida; não é uma captura de tela.

Imagens usadas no vídeo:

| Imagem | O que mostra |
| --- | --- |
| [`00-rotavital-arraydeque.png`](evidencias/00-rotavital-arraydeque.png) | Fila em memória do Rota Vital (`ArrayDeque` e `poll()`) |
| [`02-codigo-consumidor.png`](evidencias/02-codigo-consumidor.png) | `consumidor.py`, com `processar` e `delete_message` em destaque |
| [`03-codigo-produtor.png`](evidencias/03-codigo-produtor.png) | `produtor.py`, com o laço dos 20 pedidos e a mensagem inválida em destaque |
| [`08-fechamento-rotavital.png`](evidencias/08-fechamento-rotavital.png) | Tela de requisição de hemocomponente do Rota Vital |

Em [`evidencias/video/`](evidencias/video/) ficam o log da execução de 15/11/2026 com os quatro terminais
([`execucao.txt`](evidencias/video/execucao.txt)) e os quadros gerados a partir dele, mostrados em
[Resultados](#resultados).

<h2 align="center" id="fontes"> 📚 Fontes: <br>
<img src="https://img.shields.io/badge/-Documenta%C3%A7%C3%A3o-111827?style=flat&logo=readthedocs&logoColor=8CA1AF" height="22"/>
</h2>

- [Filas padrão do SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Filas de mensagens mortas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [ElasticMQ](https://github.com/softwaremill/elasticmq)

<h2 align="center" id="uso-de-ia"> 🤖 Uso de IA: <br>
<img src="https://img.shields.io/badge/-PO--CESAR--021-111827?style=flat&logo=claude&logoColor=D97757" height="22"/>
</h2>

Declaração conforme a PO-CESAR-021.

- **Ferramenta:** Claude Code (modelo Claude Opus 5.5 e Fable).
- **Finalidade:** instalar as ferramentas, executar os passos no meu computador e coletar os logs; investigar o caso das
  mensagens atrasadas depois de parar um consumidor; montar o experimento opcional da DLQ; gerar as imagens a partir dos
  logs; redigir este README e o rascunho das respostas; preparar o roteiro do vídeo.
- **Como validei:** gravei o [vídeo](https://youtu.be/vUE00Px_CaE) executando eu mesmo, ao vivo, o roteiro nos
  terminais do macOS.