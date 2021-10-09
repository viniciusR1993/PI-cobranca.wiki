### Pré-Requisitos

Antes de iniciar o dono do repositorio precisa adicionar o novo integrante no repositorio e o novo integrante clicar no link que será enviado por email a ele.

Caso o novo integrante não possua o toke (obrigatorio para o push) configura-lo em settings > developer settings > Personal Access tokens > Generete new token, na sua conta do git
Caso deseje que o token fique salvo na sua maquina, use o comando apos estar configurado o git:
git config --global credential.helper manager

Instale o gitHub na maquina, caso você não tenha instalado: 
https://git-scm.com/downloads

### Clonando repositorio remoto

Após isso selecione um locar onde você deseja manter a pasta do repositorio, por exemplo: 
C:\Users\Vinicius\go
Lembre de não criar a pasta do projeto

Clique com o botão direito em um local em branco e depois em Git Bash Here, para abrir um terminal do git no local de onde vai ser clonado o repositorio.

O comando para clonar esse repositorio é:
git clone https://github.com/viniciusR1993/PI-cobranca.git

### Configurando o repositorio Local

Configure seu email e nome com os comandos:
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

Inicie o git na pasta local:
git init

Selecione a branch desejada:
git branch -M main

Adicione o repositorio:
git remote add origin https://github.com/viniciusR1993/PI-cobranca.git

### Subindo alterações para o repositorio remoto

Adicione os arquivos a ser seguido:
git add .

Commita as alterações:
git commit -m "first commit"

Suba as alterações para o repositorio remoto:
git push -u origin main

### Atualizando o repositorio local

Caso você deseje carregar as alterações no seu repositorio local use o comando:
git pull

### Comparando repositorio remoto e local
git status