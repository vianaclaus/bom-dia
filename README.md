# Bom Dia com Carinho

Toque em **Bom dia** e receba um cartão ilustrado com uma mensagem de carinho.
De segunda a quinta o cartão termina com "Bom dia!"; na sexta, no sábado e no domingo,
com "Feliz sexta-feira!", "Feliz sábado!" ou "Feliz domingo!".

**Frases:** 463 frases (em `frases.js`), escolhidas no laboratório de frases: poéticas, de ânimo,
de sabedoria, bem-humoradas, de família e amizade, versinhos, saúde e algumas curtinhas, além de
frases especiais para sexta, sábado e domingo. Cada pessoa só volta a ver uma frase depois de passar
por todas as outras (o app guarda isso no próprio celular). Para acrescentar frases, coloque-as
sempre no fim da lista da categoria.

**Ao abrir:** o app já mostra uma figurinha nova (não existe mais tela de abertura fixa).

**Imagens:** primeiro o app tenta uma imagem nova, gerada na hora pelo Pollinations (gratuito, uma
imagem a cada 45 segundos por aparelho, com uma pequena marca no canto). Quando ela não está pronta,
usa o acervo do site (`imagens/acervo/`, listado em `imagens/acervo.json`, mais as fotos aprovadas).
Cada celular sorteia o acervo numa ordem própria e só repete uma imagem depois de ver todas.

Cada toque sorteia uma figurinha entre 19 estilos (fotos e desenhos, cada um com seu tipo
de letra), escolhidos num laboratório de gosto. Os estilos favoritos aparecem com mais frequência
e o mesmo estilo nunca se repete duas vezes seguidas.

Feito para ser fácil de ler: letra grande, botões grandes e opção de aumentar a letra
ou ouvir a mensagem em voz alta.

**Enviar pelo WhatsApp:** no celular, o botão verde abre a lista de aplicativos com a
imagem do cartão já anexada. É só escolher o WhatsApp e a pessoa.

Site: https://vianaclaus.github.io/bom-dia/

Tudo roda no próprio navegador (`index.html`), sem servidor e sem coleta de dados.
Fotos: [Unsplash](https://unsplash.com) (licença Unsplash, uso livre).
