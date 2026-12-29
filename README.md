# 🏘️ 🤝 🎁

# Plataforma de Doações do Bairro

**Pessoas anunciam itens para doar e ONGs do bairro fazem a reserva.**
👕 Roupas · 🪑 Móveis · 📚 Livros · 🧸 Brinquedos

</div>

## 🎯 Objetivo
Ajudar as doações a chegarem a quem precisa e praticar Java e trabalho em equipe.

## ⚙️ Como vai funcionar
```mermaid
flowchart LR
    A["👤 Doador se cadastra"] --> B["📸 Anuncia o item"]
    B --> C["🔎 ONG busca e filtra"]
    C --> D["📌 ONG reserva"]
    D --> E["📦 Retirada combinada"]
    E --> F["✅ Item doado"]
```

## 🧑‍🤝‍🧑 Perfis
| Perfil | O que pode fazer |
|--------|------------------|
| Doador | Anunciar, editar e remover os próprios itens; confirmar a entrega |
| ONG | Buscar, filtrar, reservar e cancelar reservas |

## 🚀 Primeira versão
- [ ] Cadastro e login com os dois perfis
- [ ] Anunciar item com título, descrição, categoria, bairro e uma foto
- [ ] Listar itens, buscar por nome e filtrar por categoria e bairro
- [ ] ONG reserva um item disponível

## 📏 Regras
- Status do item: `DISPONIVEL` → `RESERVADO` → `DOADO`
- Um item só pode ter uma reserva ativa
- Se a reserva for cancelada, o item volta a ficar disponível
- O endereço e o contato do doador não aparecem na listagem pública, só para a ONG que reservou

## 🗂️ Dados principais
- **Usuário:** nome, e-mail, senha (criptografada), perfil, bairro, contato
- **Item:** título, descrição, categoria, bairro, foto, status, doador
- **Reserva:** item, ONG, data, situação

## 🔮 Depois da primeira versão
Várias fotos por item, aprovação de ONGs e avisos por e-mail.

## 🛠️ Tecnologias
- Back-end: Java com Spring Boot (API REST) e Spring Security
- Banco de dados: H2 para começar
- Fotos: salvas em uma pasta do servidor, com o caminho no banco
- Front-end: HTML, CSS e JavaScript

## 👥 Equipe
| Nome | Responsável por | GitHub |
|------|-----------------|--------|
| Fausantosdev | Reservas, busca e filtros | a definir |
| Nicolas | Integração front e back | a definir |
| Andrei | Telas | a definir |
| Arthur | Cadastro, login e perfis | @tutuhpjl |
| Rafael | Itens e upload de fotos | a definir |

## 📒 O que cada um fez
Status: ⬜ a fazer · 🟡 fazendo · ✅ feito

| Nome | Tarefa atual | Status | O que já entregou |
|------|--------------|--------|-------------------|
| Arthur | Cadastro, login e perfis | ⬜ | Criou o repositório e o README |
| Andrei | Telas | ⬜ | - |
| Nicolas | Integração front e back | ⬜ | - |
| Rafael | Itens e upload de fotos | ⬜ | - |
| Fausantosdev | Reservas, busca e filtros | ⬜ | - |

## ▶️ Como rodar o projeto
1. Clone o repositório (só na primeira vez):
   ```bash
   git clone https://github.com/tutuhpjl/doa-bairro.git
   cd doa-bairro
   ```
2. Com o projeto Spring Boot criado (usando Maven), rode `./mvnw spring-boot:run` (no Windows: `.\mvnw.cmd spring-boot:run`).

## 🌿 Como trabalhar em uma tarefa
1. Atualize a sua `main`:
   ```bash
   git switch main
   git pull
   ```
2. Crie uma branch para a tarefa:
   ```bash
   git switch -c feature/nome-da-tarefa
   ```
3. Faça as alterações e salve em commits pequenos:
   ```bash
   git add .
   git commit -m "Adiciona tela de login"
   ```
4. Envie para o GitHub:
   ```bash
   git push -u origin feature/nome-da-tarefa
   ```
5. No GitHub, abra um **Pull Request** e peça para um colega revisar.
6. Depois de aprovado, faça o merge.

## 📝 Combinados
- Ninguém envia código direto para a `main`.
- Cada tarefa tem um responsável.
- Senhas e chaves ficam no `.env`, que deve estar no `.gitignore`.
- Travou por muito tempo? Pede ajuda no grupo.
- Reunião rápida toda semana: o que fiz, o que vou fazer e onde travei.

## 📋 Tarefas
Acompanhe em: [Issues do repositório](https://github.com/tutuhpjl/doa-bairro/issues)

