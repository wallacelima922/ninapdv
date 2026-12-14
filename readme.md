# 🍔 Nina PDV — Sistema de Ponto de Venda & KDS

O **Nina PDV** é um sistema de **Ponto de Venda (PDV)** desktop completo, moderno e de alta performance, desenvolvido especialmente para lanchonetes, hamburguerias, fast-foods, restaurantes e operações de delivery. Construído com arquitetura nativa de última geração e banco de dados local **SQLite**, garante velocidade instantânea, baixíssimo consumo de memória e operação **100% offline** (sem depender de internet para vender).

> **📥 Download Direto:**
> [![Baixar no Dropbox](https://img.shields.io/badge/Download_Instalador-Dropbox-0061FF?style=for-the-badge&logo=dropbox&logoColor=white)](https://www.dropbox.com/seu-link-de-download-aqui)
> *(Substitua o link acima pelo link de compartilhamento do seu instalador no Dropbox)*

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Download e Instalação](#-download-e-instalação)
- [Funcionalidades Detalhadas](#-funcionalidades-detalhadas)
- [Atalhos de Teclado](#-atalhos-de-teclado)
- [Acesso Padrão](#-acesso-padrão)
- [Tecnologias e Arquitetura](#-tecnologias-e-arquitetura)
- [Roadmap de Evolução](#-roadmap-de-evolução)

---

## 🚀 Visão Geral

O **Nina PDV** foi projetado para eliminar os gargalos de atendimento rápido no balcão, gestão de entregas e comunicação com a cozinha. Diferente de sistemas web que travam quando a internet oscila, o **Nina PDV** roda nativamente no Windows, armazenando todas as vendas, clientes e configurações com segurança no próprio computador, além de oferecer sincronização em tempo real com telas de cozinha (**KDS**) via cabo (segundo monitor) ou rede Wi-Fi local (tablets/smartphones).

---

## 💾 Download e Instalação

### Requisitos do Sistema
* **Sistema Operacional:** Windows 10 ou Windows 11 (64-bit).
* **Espaço em Disco:** ~50 MB livres.
* **Componente:** Microsoft Edge WebView2 (já instalado nativamente na maioria dos computadores Windows 10/11).

### Como Instalar
1. Clique no botão **[Baixar no Dropbox](https://www.dropbox.com/seu-link-de-download-aqui)** no topo desta página para baixar o instalador do **Nina PDV** (`.exe` ou `.msi`).
2. Execute o arquivo baixado e siga as instruções simples na tela.
3. Abra o **Nina PDV** pelo atalho criado na Área de Trabalho. O banco de dados será configurado automaticamente na primeira execução.

---

## ✨ Funcionalidades Detalhadas

### 1. 🔐 Controle de Acesso e Perfis (PIN)
* **Login Rápido por PIN:** Autenticação ágil de 4 dígitos para troca rápida de operadores no balcão.
* **Níveis de Permissão:**
  * **Administrador (`admin`):** Acesso irrestrito ao Dashboard, Relatórios, Gestão de Estoque, Cardápio, Equipe, Turnos e Configurações do Sistema.
  * **Operador de Caixa (`caixa`):** Acesso focado na operação diária (Vendas, Mesas, Clientes, Motoboys, Cozinha e Histórico).

### 2. 💰 Controle de Caixa e Turnos
* **Abertura de Turno:** Bloqueio automático da tela de vendas enquanto o caixa estiver fechado, exigindo a declaração do **Fundo Inicial de Troco**.
* **Acompanhamento em Tempo Real:** Cálculo automático do saldo esperado na gaveta (Fundo Inicial + Vendas em Dinheiro - Trocos) separado de recebimentos via PIX e Cartão.
* **Fechamento e Auditoria:** Encerramento de turno com emissão automática de comprovante de fechamento e histórico completo de turnos anteriores com opção de reimpressão.

### 3. 🛒 Frente de Caixa (PDV / Balcão Rápido)
* **Catálogo Visual e Filtrável:** Organização por categorias dinâmicas, ícones personalizados e busca instantânea por nome.
* **Gestão Inteligente de Adicionais:** Modal interativo para adicionar extras (ex: *Cheddar Extra*, *Bacon*) com controle de quantidade, podendo vincular adicionais a categorias específicas ou a todo o cardápio.
* **Checkout Flexível e Pagamento Múltiplo:**
  * Suporte para pedidos de **Balcão**, **Mesa** e **Delivery**.
  * Aplicação de descontos em **Valor Fixo (`R$`)** ou **Porcentagem (`%`)**.
  * **Pagamento Dividido (Múltiplo):** Permite que o cliente pague parte em Dinheiro, parte no PIX e parte no Cartão no mesmo pedido, com cálculo automático de saldo restante e troco.
* **Feedback Visual e Sonoro:** Notificações *Toast* personalizadas e tela de celebração animada ao concluir cada venda.

### 4. 🍽️ Módulo de Mesas (Opcional)
* **Ativação Sob Demanda:** Pode ser ativado ou desativado nas configurações dependendo do perfil do estabelecimento (Restaurante vs. Fast-Food).
* **Mapa do Salão:** Visualização rápida de mesas **Livres** e **Ocupadas** com o valor parcial consumido em cada conta.
* **Lançamento Parcial:** Permite lançar novos itens na mesa e enviá-los diretamente para a produção na cozinha sem encerrar a conta do cliente.

### 5. 👨‍🍳 Tela da Cozinha Interativa — KDS (Kitchen Display System)
* **Sincronização Bidirecional:** O que a cozinha atualiza reflete instantaneamente no painel de supervisão do caixa e vice-versa.
* **Modos de Operação:**
  * **Monitor Secundário (HDMI):** Abre uma janela independente arrastável para uma segunda tela na cozinha.
  * **Rede Local Wi-Fi (Tablet/PC):** Gera um link de acesso local via IP para que qualquer tablet ou navegador na mesma rede opere como monitor da cozinha.
* **Fluxo de Preparo & Cronômetro:**
  * Cards coloridos por status: **Pendente** (Amarelo) → **Preparando** (Laranja) → **Pronto** (Verde) → **Entregue**.
  * Cronômetro individual por pedido que muda de cor conforme o tempo de espera aumenta (alerta visual crítico após 15 minutos) e alerta sonoro para novos pedidos.
* **Filtro de Produção:** Produtos marcados como *"Apenas Balcão"* (como refrigerantes em lata) não poluem a tela da cozinha.

### 6. 🛵 Gestão de Delivery e Acerto de Motoboys
* **Base de Clientes:** Busca rápida por telefone ou nome durante o checkout, além de suporte para **Entrega Avulsa** (sem necessidade de cadastro prévio).
* **Regras de Acerto Flexíveis:** Cadastro de entregadores com 4 modelos de remuneração configuráveis:
  1. *100% das Taxas de Entrega*
  2. *Diária Fixa*
  3. *Diária Fixa + Taxa Fixa por Entrega*
  4. *Mensalista / Semanal (Acerto externo)*
* **Comprovante de Acerto:** Cálculo automático das entregas do dia e impressão de recibo de acerto individual para assinatura do motoboy.

### 7. 📦 Gestão de Cardápio e Estoque Avançado
* **Controle de Inventário:** Definição de produtos com estoque controlado ou venda ilimitada (ideal para lanches feitos na hora).
* **Alertas Automáticos:** Badges de aviso diretamente nos cards do PDV quando o item está com estoque baixo ($\le 5$ unidades) ou **Esgotado** (bloqueando a venda).
* **Painel de Estoque Avançado:** Tabela dedicada com busca, ordenação e botões rápidos (`+` / `-`) para ajuste ágil de inventário.

### 8. 📊 Dashboard Gerencial e Relatórios
* **Dashboard em Tempo Real:**
  * KPIs de Faturamento do Dia (com comparativo percentual em relação ao dia anterior), Nº de Pedidos, Ticket Médio e Alertas de Estoque.
  * Gráfico de barras com o faturamento dos últimos 7 dias.
  * Ranking **Top 5 Produtos** mais vendidos e barra de distribuição por método de pagamento.
* **Relatórios Detalhados:** Filtros por período (*Hoje, Ontem, Última Semana, Último Mês* ou *Data Personalizada*), desempenho por atendente, histórico de entregas e **Exportação em CSV** formatada para abrir diretamente no Microsoft Excel.

### 9. 🖨️ Impressão de Comandas e Backup
* **Personalização de Cupom:** Configuração de Nome Fantasia, CNPJ/NIF, Endereço, Telefone, Mensagem de Rodapé e upload de Logotipo da loja.
* **Impressão Segmentada:** Geração de recibos específicos para o **Cliente** (com valores), **Cozinha** (focado apenas em itens, quantidades e adicionais), **Fechamento de Caixa** e **Acerto de Motoboy**.
* **Backup Automático:** Rotina nativa que gera cópias de segurança do banco de dados diretamente na pasta de Downloads do computador.

---

## ⌨️ Atalhos de Teclado

Para agilizar a operação no balcão sem depender do mouse:

| Tecla | Ação |
| :--- | :--- |
| **`F2`** | Abre a tela de Checkout / Finaliza a venda (quando no checkout) |
| **`F4`** | Foca instantaneamente na barra de pesquisa de produtos |
| **`F8`** | Abre a tela de Supervisão da Cozinha (quando ativada) |
| **`ESC`** | Fecha qualquer modal aberto no sistema |

---

## 🔑 Acesso Padrão

Na primeira execução do **Nina PDV**, o sistema cria automaticamente um usuário administrador padrão para configuração inicial:

* **Operador:** Admin
* **PIN de Acesso:** `1234`

> *Recomenda-se cadastrar os operadores da equipe e alterar o PIN padrão na aba **Painel de Gestão > Gestão de Equipa**.*

---

## 🛠️ Tecnologias e Arquitetura

* **Interface:** React + Tailwind CSS
* **Motor Desktop & Segurança:** Tauri v2 (Rust)
* **Banco de Dados:** SQLite Embarcado (100% Local e Offline)

---

## 🗺️ Roadmap de Evolução

- [x] Frente de Caixa (PDV) com pagamento múltiplo e cálculo de troco
- [x] Tela de Cozinha (KDS) interativa com sincronização bidirecional
- [x] Dashboard gerencial e exportação de relatórios em CSV
- [ ] Comunicação direta com impressoras térmicas via comandos **ESC/POS** (USB/Rede)
- [ ] Ativação do módulo de licenciamento por **HWID** (Hardware ID)
- [ ] Integração com APIs de delivery (iFood / WhatsApp Bot)