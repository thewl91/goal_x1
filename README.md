# Gol a Gol — goal_x1

Jogo 1x1 rápido, em JavaScript, para festa.
Uma sala única, 26 pessoas ao mesmo tempo, até em redes diferentes.

Link publicado (GitHub Pages): https://thewl91.github.io/goal_x1/

## Como jogar

1. Abra o link do jogo.
2. Escreva seu nome e entre na sala.
3. Na sala, toque no nome de quem está aguardando para desafiar.
4. Quem recebe vê "Você foi desafiado!" e aceita ou recusa.
5. Aceitou? Contagem de 5 segundos e começa a partida.
6. Quem fizer mais gols no tempo vence.
7. No fim: revanche, voltar para a sala ou sair.
8. Durante a partida dá para desistir — a vitória vai para o outro jogador.

Controles: arrastar o dedo / mouse ou WASD / setas.

Senha do anfitrião (engrenagem na sala): **1234**
Lá você configura tempo da partida (1 a 5 min, padrão 2 min), velocidade da bola, tamanho do gol e som.

## Multiplayer real via Firebase

Esta versão já tem o código do Firebase Realtime Database dentro do `index.html`:
presença real na sala, desafios reais entre aparelhos, desafiante como host
da física/bola/placar, contagem sincronizada e ranking no banco.

Sem configuração, o jogo avisa e roda só a demonstração local.

### Ligar o Firebase (grátis)

1. Acesse https://console.firebase.google.com e crie o projeto `gol-a-gol-festa`.
2. Em Build > Realtime Database, crie o banco em `us-central1`, modo de teste para a festa.
3. Em Configurações do projeto > Suas apps > Web, registre o app e copie o `firebaseConfig`.
4. Cole o config de uma destas formas:
   - na tela do jogo, no campo de configuração do Firebase (só vale para aquela sessão), ou
   - no arquivo `index.html`, no bloco `CONFIG.firebase` no topo do script.
5. Em Realtime Database > Regras, cole o conteúdo de `firebase-rules.json` e publique.

O plano gratuito Spark aguenta 100 conexões simultâneas. 26 pessoas cabem com folga.

### Estrutura no banco

```
salas/sala-unica/jogadores/{id}  -> quem está aguardando
salas/sala-unica/desafios/{id}   -> desafios enviados
salas/sala-unica/partidas/{id}   -> partida, placar, bola e timer
salas/sala-unica/config          -> tempo, velocidade, tamanho do gol
```

## GitHub Pages

Este repositório já está publicado em https://thewl91.github.io/goal_x1/
(Settings > Pages > Deploy from a branch > main > / (root)).

Cada push para a branch `main` atualiza o site em 1 a 2 minutos.

## Teste antes da festa

1. Abra o link em 2 celulares, um no Wi-Fi e outro no 4G.
2. Entre com 2 nomes diferentes.
3. Um desafia o outro, aceita, joga 1 partida curta.
4. Se os dois se veem na sala e o placar mexe nos dois, o Firebase está ligado.
