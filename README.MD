QUESTÃO 1:

Criar o branch:
"git branch feature-ia-inimigo"

Alternar para o novo branch:
"git checkout feature-ia-inimigo"

Siumlar a criação do arquivo:
"New-Item InimigoIA.cs -ItemType File"

Verificar se está no branch correto:
"git status"


QUESTÃO 2:

# Verificar o status do repositório
git status

# Adicionar apenas o arquivo InimigoIA.cs ao Stage
git add InimigoIA.cs

# Realizar o commit
git commit -m "Adicionada lógica de movimento do inimigo


QUESTÃO 3:

"git log"

Esse comando exibe:

-Autor
-Data
-Mensagem do commit
-Hash do commit


QUESTÃO 4:

# Voltar para a branch principal
git checkout main

# Fazer o merge
git merge feature-ia-inimigo

Se ocorrer conflito:
# Verificar quais arquivos estão em conflito
git status

Após corrigir manualmente o arquivo:
"git add InimigoIA.cs"

"git commit"


QUESTÃO 5:

# Adicionar o arquivo ao Stage
git add InimigoIA.cs

# Fazer o commit
git commit -m "Refatoração: Adicionado método de verificação de saúde"


QUESTÃO 6:

B) git restore InimigoIA.cs


QUESTÃO 7:

Tag leve (lightweight):
"git tag v1.0"

Tag anotada (annotated):
"git tag -a v1.0 -m "Versão estável 1.0"


QUESTÃO 8:

 git remote add origin git@github.com:tholiveiraa/ProvaThales.git


 QUESTÃO 9:

 "git push -u origin feature-ia-inimigo"

 O parâmetro -u configura o upstream (rastreamento) da branch, facilitando futuros comandos git push e git pull