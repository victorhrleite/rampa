# Site do Rampa — como publicar no GitHub Pages

Este pacote tem o site pronto: um único arquivo, `index.html`, com tudo dentro
(texto, visual, imagens e a parte interativa). Não precisa instalar nada nem
saber programar. Você só precisa de uma conta gratuita no GitHub e de uns
10 minutos.

## Passo a passo

### 1. Criar a conta no GitHub (se ainda não tiver)
- Acesse https://github.com e clique em **Sign up**.
- Use um e-mail que você lê sempre. Sugestão de nome de usuário: algo curto e
  profissional, porque ele vai aparecer no endereço do site. Exemplos:
  `profvictorleite` ou `rampaeducacao`.

### 2. Criar o repositório do site
- Logado, clique no **+** no canto superior direito → **New repository**.
- **Repository name**: use `rampa-site` (simples) — ou, se quiser o endereço
  mais limpo possível, nomeie exatamente `SEUUSUARIO.github.io`
  (trocando SEUUSUARIO pelo seu nome de usuário). Com esse nome especial, o
  site fica em `https://SEUUSUARIO.github.io`, sem nada depois.
- Marque **Public** (precisa ser público para o Pages gratuito funcionar).
- Não precisa marcar nenhuma caixinha extra. Clique em **Create repository**.

### 3. Enviar o arquivo do site
- Na página do repositório novo, clique em **uploading an existing file**
  (ou **Add file → Upload files**).
- Arraste o arquivo **`index.html`** deste pacote para a área de envio.
  Atenção: envie o `index.html` solto, não a pasta nem o zip inteiro.
- Embaixo, clique em **Commit changes**.

### 4. Ligar o GitHub Pages
- No repositório, clique em **Settings** (engrenagem, no topo).
- No menu da esquerda, clique em **Pages**.
- Em **Build and deployment → Branch**, escolha **main** e a pasta **/ (root)**.
- Clique em **Save**.
- Espere 1 a 3 minutos e recarregue a página: vai aparecer o endereço do
  site, algo como `https://SEUUSUARIO.github.io/rampa-site/`
  (ou `https://SEUUSUARIO.github.io/` se você usou o nome especial).

Pronto: esse é o link para mandar para professores, colocar na bio do
Instagram e na descrição do app.

## Como atualizar o site depois

Quando quiser trocar texto, preço ou o link de compra:
1. Peça a alteração e receba o `index.html` novo.
2. No repositório, clique em **Add file → Upload files** e envie o novo
   `index.html` por cima do antigo.
3. **Commit changes**. Em poucos minutos o site atualiza sozinho.

Duas trocas que já estão previstas:
- O botão de compra do ebook hoje é um espaço reservado (Hotmart, R$ 37).
  Quando tiver o link real do produto, a gente coloca ele no botão.
- O botão "Em breve na Play Store" vira o link da loja quando o app for
  publicado.

## Domínio próprio (quando quiser, ~R$ 40/ano)

1. Registre o domínio no https://registro.br (ex.: `rampaeducacao.com.br`).
2. No Registro.br, na edição de DNS do domínio, crie um registro **CNAME**
   do subdomínio `www` apontando para `SEUUSUARIO.github.io`.
   Para o domínio sem `www`, o GitHub pede registros **A** para os IPs dele
   (a tela de Pages mostra os endereços atuais).
3. No GitHub: **Settings → Pages → Custom domain**, digite o domínio e salve.
4. Marque **Enforce HTTPS** quando a opção liberar (leva alguns minutos).

O site continua hospedado de graça no GitHub; você só paga o domínio.

## O que tem neste pacote

- `index.html` — o site inteiro, em um arquivo só. Funciona abrindo direto
  no navegador e no GitHub Pages, em qualquer endereço.
- `README.md` — este guia.

Contato do autor: profvictorleite@gmail.com
