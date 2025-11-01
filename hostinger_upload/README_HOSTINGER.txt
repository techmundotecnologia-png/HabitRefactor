==============================================
QUIZ NAIPER'S CLUB - INSTALACAO NA HOSTINGER
==============================================

PASSO 1: CRIAR O BANCO DE DADOS
1. Acesse o Painel da Hostinger
2. Va em "Bancos de Dados MySQL"
3. Crie um banco chamado: naipers_quiz
4. Anote: Host, Nome do banco, Usuario e Senha

PASSO 2: IMPORTAR AS TABELAS
1. Clique em "phpMyAdmin" ao lado do banco
2. Selecione o banco naipers_quiz
3. Aba "Importar" > Escolha database.sql
4. Clique em "Executar"

PASSO 3: CONFIGURAR CREDENCIAIS
Edite o arquivo config.php:

define('DB_HOST', 'localhost');
define('DB_NAME', 'naipers_quiz');
define('DB_USER', 'seu_usuario');
define('DB_PASS', 'sua_senha');

define('ADMIN_USER', 'admin');
define('ADMIN_PASS', 'SuaSenhaForte123!');

PASSO 4: FAZER UPLOAD
1. Acesse o Gerenciador de Arquivos
2. Va para public_html
3. Fa upload de TODOS os arquivos deste ZIP
4. Aguarde o upload completar

PASSO 5: TESTAR
- Quiz: https://seudominio.com/
- Login: https://seudominio.com/login.php
- Dashboard: https://seudominio.com/dashboard.php

IMPORTANTE:
- MUDE a senha do admin no config.php!
- Use senha forte com letras, numeros e simbolos
- Nao compartilhe as credenciais

SUPORTE:
- Quiz nao abre? Verifique se todos os arquivos foram enviados
- Login nao funciona? Confira as credenciais no config.php
- Metricas nao aparecem? Verifique se o database.sql foi importado

Parabens! Seu quiz esta pronto!
