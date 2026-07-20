# 🦈 Santa Group AFL

Sistema web desenvolvido para o treinamento e gerenciamento da equipe **AFL (Afiliados)** da Santa Group.

## 📖 Sobre

A plataforma foi criada para centralizar materiais de treinamento, métodos de vendas e permitir que administradores controlem o acesso dos afiliados através de um painel simples e intuitivo.

---

## ✨ Funcionalidades

- 🔐 Sistema de Login
- 👑 Login de Administrador
- 👤 Login de Usuários
- 📚 Área de Treinamento AFL
- 🎥 Vídeos de Treinamento
- 📎 Materiais de Apoio
- ➕ Criação de Usuários
- 🗑️ Remoção de Usuários
- 🚪 Sistema de Logout
- 💾 Armazenamento utilizando LocalStorage

---

## 🎨 Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript
- TailwindCSS
- Google Fonts (Inter)

---

## 📂 Estrutura

```
/
├── login.html
├── index.html
└── README.md
```

---

## 🔑 Sistema de Acesso

O projeto possui dois níveis de acesso:

### Administrador

Pode:

- Criar usuários
- Excluir usuários
- Acessar o painel administrativo
- Visualizar todos os acessos cadastrados

### Usuário

Pode:

- Fazer login
- Acessar os conteúdos de treinamento

---

## 💾 Banco de Dados

Atualmente o sistema utiliza apenas o navegador para armazenar informações.

São utilizadas as seguintes chaves:

```
afl_users
afl_session
```

Não existe banco de dados externo.

---

## 🚀 Como executar

1. Faça o download do projeto.

2. Abra a pasta.

3. Execute:

```
login.html
```

ou utilize uma extensão como **Live Server** no VS Code.

---

## 📱 Layout

Interface moderna utilizando:

- Tema Dark
- Detalhes em dourado
- Cartões com Blur
- Responsivo para Desktop e Mobile

---

## 📚 Conteúdo disponível

O sistema possui:

- Estratégias de Venda
- Métodos AFL
- Controle da Conversa
- Fechamento
- Gestão de Energia
- Vídeos de Treinamento
- Material de Apoio

---

## 🔒 Segurança

O sistema realiza:

- Controle de Sessão
- Bloqueio de acesso sem login
- Diferenciação entre Administrador e Usuário
- Persistência da sessão utilizando LocalStorage

> **Importante:** Como os dados ficam armazenados no navegador (LocalStorage), este projeto é indicado apenas para estudos, protótipos ou uso interno. Para produção, recomenda-se utilizar um backend com autenticação segura e banco de dados.

---

## 📌 Melhorias Futuras

- Banco de Dados MySQL
- API em Node.js
- Criptografia de Senhas (bcrypt)
- Recuperação de Senha
- Registro de Logs
- Dashboard com Estatísticas
- Controle de Permissões
- Cadastro de Treinamentos
- Upload de Arquivos
- Sistema de Ranking AFL

---

## 👨‍💻 Desenvolvido por

**Santa Group**

Todos os direitos reservados © 2026.
