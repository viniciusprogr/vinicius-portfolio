# Portfólio de Vinicius de Santana Rodrigues

**No ar:** [viniciussr-portfolio.vercel.app](https://viniciussr-portfolio.vercel.app)

[![Página inicial do portfólio, com a malha 3D de tecnologias e Java no centro](assets/preview.jpg)](https://viniciussr-portfolio.vercel.app)

Portfólio de desenvolvedor backend Java, com foco em microsserviços e IA generativa. É um site estático, sem framework e sem etapa de build: HTML, CSS e JavaScript em dois arquivos.

## O que tem no site

| Seção | Destaque |
| :-- | :-- |
| Início | Malha 3D interativa em Three.js com as tecnologias que uso, ligadas como microsserviços e com Java no centro. Os pulsos laranja são mensagens entre elas; dá para arrastar e girar. |
| Sobre | Um record Java que descreve quem eu sou, com uma "sugestão de IA" que se aceita com Tab, como no Cursor. |
| IA | Como uso Claude, Cursor e Antigravity para construir, e como coloco IA dentro do produto. |
| Experiência | Linha do tempo: freelancer desde 2025 e ICTI Solucion. |
| Projetos | Demonstrações interativas do [DocMatch](https://github.com/viniciusprogr/DocMatch/tree/develop) (intenção, ranking por score e parada em emergência) e do [FoodAI](https://github.com/viniciusprogr/RecommendedFood) (Function Calling). |
| Habilidades | Organizadas como a saída do `mvn dependency:tree`, com onde usei cada uma. |
| Contato | E-mail e telefone com botão de copiar, LinkedIn e currículo. |

O currículo também está em versão web, em [`curriculo.html`](curriculo.html), e em PDF, em [`assets/`](assets/).

## Estrutura

```
.
├── index.html       # o site inteiro: estilos, conteúdo e scripts (malha 3D e demonstrações)
├── curriculo.html   # currículo online, pronto para imprimir
└── assets/
    ├── foto-perfil.jpg
    ├── curriculo-vinicius-de-santana-rodrigues.pdf
    ├── favicon.svg, favicon-32.png, apple-touch-icon.png
    └── preview.jpg  # imagem deste README
```

## Rodar localmente

```bash
python -m http.server 5178
```

Depois, abra `http://localhost:5178`. O Three.js (r128) e as fontes vêm de CDN, então é preciso internet.

## Decisões

- **Sem framework:** o site carrega rápido e qualquer pessoa entende o código abrindo um arquivo.
- **Acessibilidade:** foco visível no teclado, menu mobile com `aria-expanded` e Esc, textos alternativos, e animações que respeitam `prefers-reduced-motion`.
- **Responsivo:** a malha 3D ganha um palco próprio acima do texto em celulares e tablets na vertical.
- **Demonstrações honestas:** as simulações usam dados de exemplo, e o site avisa isso abaixo de cada uma.

## Deploy

Hospedado na Vercel. Cada push na `main` publica uma nova versão.

## Contato

[LinkedIn](https://www.linkedin.com/in/vinicius-de-santana-rodrigues-709570207/) · [GitHub](https://github.com/viniciusprogr) · vnsrodrigues10@gmail.com
