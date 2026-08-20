# Diagnóstico de custos de portfólio

Apresentação web de página única, scroll-driven, com o diagnóstico de custos de um
portfólio de R$ 21.500.713 distribuído entre Banco Safra e Itaú, posição de 30/06/2026.

Arquivo único e autocontido: sem build, sem dependências externas, sem chamadas de rede.
Basta abrir `index.html` no navegador.

## Publicar no GitHub Pages

1. Crie o repositório e envie o conteúdo desta pasta na raiz:

   ```
   git init
   git add .
   git commit -m "Diagnóstico de custos de portfólio"
   git branch -M main
   git remote add origin git@github.com:USUARIO/REPOSITORIO.git
   git push -u origin main
   ```

2. No repositório, vá em **Settings → Pages** e em *Source* selecione
   **Deploy from a branch**, branch `main`, pasta `/ (root)`.

3. O endereço fica disponível em poucos minutos:
   `https://USUARIO.github.io/REPOSITORIO/`

O arquivo `.nojekyll` já está incluído para que o GitHub sirva os arquivos sem
processamento adicional.

## Conteúdo

| Seção | Assunto |
| --- | --- |
| Hero | Custo anual de administração: R$ 135.767 |
| 01 | Composição do patrimônio entre fundos, COE e collars |
| 02 | Ranking de custo por fundo, com taxa, saldo e CNPJ |
| 03 | Efeito composto do custo em 1, 3, 5 e 10 anos |
| 04 | Simulador interativo de taxa média (0,20% a 1,00%) |
| 05 | Camada oculta: performance, saída, liquidez, spread |
| 06 | Rentabilidade contra o CDI, mês a mês e fundo a fundo |
| 07 | Ganho adicional por cada R$ 1 milhão |
| 08 | Comparativo de preço e três metas de CDI |
| 09 | Próximos passos |

## Dados e metodologia

- Saldos e taxas conforme relatórios das instituições, posição de 30/06/2026.
- Série mensal da carteira Safra: Jul/25 a Jun/26.
- Rentabilidade por fundo: 12 meses encerrados em 03/08/2026, CDI de 14,65% a.a.
- O extrato do Itaú não divulga série mensal; a comparação entre instituições usa o
  acumulado de 12 meses ponderado por saldo.
- Projeções em capitalização composta, sem aportes, resgates ou variação da Selic.

## Aviso

Documento de caráter informativo. Não constitui recomendação de investimento.
Taxas conforme lâminas públicas dos fundos em ago/2026.
