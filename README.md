# SPA em React no SharePoint (SPFx)

**Web part do SharePoint Framework que funciona como uma SPA: lista, filtra e edita clientes guardados numa lista do SharePoint.**

![SPFx](https://img.shields.io/badge/SPFx-1.11-038387)
![React](https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white)

- Rotas no navegador com React Router (`HashRouter`), sem recarregar a página
- Leitura e gravação na lista com PnPjs
- Interface com Material UI e o `ListView` do PnP

## Rodar

Você precisa de uma versão do Node compatível com o SPFx 1.11, do Gulp e de um site do SharePoint com uma lista chamada `Clientes`, com as colunas `Title`, `Nome` e `DataCadastro`.

```bash
npm install
gulp serve
```

O `proxy.js` usa o `sp-rest-proxy` para acessar os dados do SharePoint a partir do ambiente local. A configuração fica em `config/private.json`, fora do repositório.

## Pastas

| Caminho | Conteúdo |
|---|---|
| `src/webparts/main/components/Main.tsx` | Lista de clientes e rotas |
| `src/webparts/main/components/FormCrud.tsx` | Formulário de cadastro e edição |
| `src/webparts/main/components/wrappedFields/` | Campos do Material UI adaptados ao formulário |
