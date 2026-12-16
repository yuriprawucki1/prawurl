# Napkin

## Preferências do usuário

- Usar Conventional Commits em todos os commits.
- Escrever a mensagem do commit em português do Brasil, com acentos.
- Tratar `staging` e `main` como ambientes separados, sem assumir produção por padrão.

## Correções

- 2026-04-26 | self | Assumi que a branch `main` era o lugar certo para publicar o fluxo de staging | Criar uma branch própria (`staging`), publicar nela e abrir PR para `main`.
- 2026-04-26 | self | A API de staging em `api.staging.prawurl.com` ficou indisponível enquanto o SSL do custom hostname provisionava | Para validar o staging da API, usar o endpoint HTTPS do `workers.dev` até o hostname customizado estabilizar.
- 2026-04-26 | user | Pediu para guardar a preferência de commits em memória do projeto | Sempre usar Conventional Commits em português do Brasil, com acentos.

## Padrões que funcionam

- Não tratar o bump do Dependabot de Vite 8.3.2 para 8.3.4 como correção do CVE-2026-140097: a faixa 8.3.0–8.3.6 continua vulnerável. A correção exige Vite >= 8.3.7 com rolldown corrigido (1.1.7, 1.2.18, 1.3.1 ou posterior).
- O achado `sharp` < 0.35.5 entra pelo Wrangler/Miniflare. Corrigir atualizando o Wrangler para uma versão que dependa de sharp >= 0.35.5, sem baixar `npm audit --audit-level=low`.
- Separar a UI em módulos pequenos quando `presentation/app.tsx` começa a concentrar roteamento, shell e views.
- Centralizar origens e nomes de ambiente em uma camada única para remover hardcodes espalhados.
- Para staging de Workers, `workers.dev` pode servir como fallback temporário de diagnóstico antes do hostname customizado terminar de provisionar.
- Promover código de staging para produção por merge de `staging` em `main`, mantendo `main` como a branch que publica produção.
- Quando os `STAGING_*` do GitHub Actions não existem, o workflow grava string vazia nos secrets do Worker; conferir os segredos antes de investigar login quebrado.
- Os callbacks OAuth de staging devem apontar para `https://api.staging.prawurl.com`; se o host ainda não responder, aguardar o TLS do domínio terminar de propagar.
- Se o botão `Run workflow` não aparecer para staging, disparar um novo push na branch `staging`; workflows que ainda não vivem na `main` podem não aparecer na UI de Actions.
- Domínios custom do Pages podem ficar `pending` mesmo depois do CNAME existir; o `pages.dev` do projeto costuma funcionar enquanto a validação/certificado termina.
- Domínio custom do Worker pode ficar anexado com sucesso e ainda falhar no TLS por alguns minutos; não trocar o frontend para ele antes de `curl https://.../health` responder 200.
- O frontend de staging deve derivar `api.staging.prawurl.com` do host atual; não reintroduzir `workers.dev` como origem estável no build de staging.
- O tema global deve ser persistido no domínio raiz do projeto (`.prawurl.com`), para sobreviver entre `staging.prawurl.com` e `app.staging.prawurl.com` sem separar preferências por subdomínio.

## Notas do projeto

- O staging usa recursos Cloudflare próprios: API Worker, Redirect Worker, Pages, D1, KV e Queue separados da produção.
- A saúde do staging da API depende de `https://api.staging.prawurl.com`; se o TLS ainda não respondeu, usar `workers.dev` só como fallback temporário de diagnóstico.
- O workflow de staging usa secrets próprios do ambiente para a aplicação, e compartilha apenas o token do Cloudflare no GitHub Actions.
