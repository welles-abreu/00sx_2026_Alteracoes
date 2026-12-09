# Painel de Créditos — Ação 00SX (LOA 2026)

Painel interativo para consulta e auditoria dos pedidos de alteração orçamentária efetivados para a **UO 53101**, **Ação 00SX** e **RP atual 2** no exercício de **2026**.

- **URL ao vivo:** https://welles-abreu.github.io/00sx_2026_Alteracoes/
- **Repositório:** https://github.com/welles-abreu/00sx_2026_Alteracoes

## Fontes de Dados

- **SIOP (Sistema Integrado de Planejamento e Orçamento — MPO/SOF)** e **SIAFI (Sistema Integrado de Administração Financeira do Governo Federal)**: pedidos de crédito efetivados, tipo de alteração, instrumento legal, documento, data de publicação e valores de suplementação e cancelamento.

## Visuais

- **Visual 1 (Bloqueios):** tipos de alteração `950`, `851` e `952`.
- **Visual 2 (Demais tipos):** todos os demais tipos de alteração orçamentária.

As tabelas permitem buscar e ordenar registros (inclusive por teclado com `Enter`/`Espaço` e suporte a `aria-sort`) por pedido, tipo, instrumento legal, documento, publicação, suplementação e cancelamento. As somas são agrupadas por esses campos.

Na fonte, os códigos `950`/`851`/`952` estão em “Tipo Alteração”; “Tipo de Crédito” contém categorias `A`/`G`/`C`. Campos sem valor aparecem como “—”.

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
