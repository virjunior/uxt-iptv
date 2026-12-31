# UXT IPTV

Player de listas **M3U** e **Xtream** para celular Android e **Android TV**, feito em Kotlin e
Jetpack Compose.

> **O UXT IPTV não fornece conteúdo.** É só um player: você usa a sua própria lista. O app não
> vende, não indica e não hospeda listas.

## Telas

![Demonstração na Android TV, só com o controle remoto](demo.gif)

| Início | Ao vivo |
| --- | --- |
| ![Tela inicial](prints/inicio.png) | ![Canais ao vivo](prints/ao-vivo.png) |
| **Guia de programação** | **Filmes** |
| ![Guia de programação](prints/guia.png) | ![Grade de filmes](prints/filmes.png) |

Os canais e títulos da demonstração e dos prints são falsos, gerados por um servidor de teste do próprio projeto.

## O que faz

- Entra com Xtream (servidor, usuário e senha) ou com um link M3U, com vários perfis.
- TV ao vivo, filmes, séries, guia de programação, busca, favoritos e continuar assistindo.
- Navegação inteira pelo controle remoto, e o mesmo APK serve o celular.
- Bloqueio de categorias por PIN, que tranca de novo ao sair do app, diagnóstico de conexão e picture-in-picture.

## Instalar

- Página de instalação: **https://uxt-iptv.pages.dev**
- Na TV, pelo app Downloader: `uxt-iptv.pages.dev/apk`
- APK mais recente: [Releases](https://github.com/virjunior/uxt-iptv/releases/latest)

A versão publicada é a 0.8, em desenvolvimento. Ela instala por cima da 0.7, da 0.6 e da 0.5 e mantém as listas. Quem ainda tem a 0.4 vai
instalar a nova como um app separado.

## Arquitetura

```
Telas (Compose) ──> ViewModels ──> Repositórios ──> Room / DataStore
                        │                └────────> Painel Xtream ou lista M3U
                        └──> Player único (Media3/ExoPlayer)
```

| Camada | Escolha |
| --- | --- |
| Linguagem | Kotlin, Android 7.0 (API 24) ou mais novo |
| Interface | Jetpack Compose e Material 3, tema escuro |
| Injeção de dependência | Hilt |
| Dados | Room, DataStore, Paging 3 |
| Rede | Retrofit, OkHttp, kotlinx.serialization |
| Vídeo | Media3 (ExoPlayer, HLS e DASH) |
| Segundo plano | WorkManager, para a sincronização diária |

## Decisões

- **Um só player no app inteiro.** Muitos painéis permitem uma conexão por vez; ao trocar de
  canal, a conexão anterior é cortada de fato.
- **Leitura tolerante.** Painéis mandam número como texto e campos faltando; listas M3U chegam com
  BOM, fim de linha do Windows ou compactadas. Há um acervo de arquivos de teste para isso.
- **Guia e listas lidos em fluxo** e gravados em lotes, para caber em TV box com pouca memória.
- **Credenciais cifradas** com chave no Android Keystore.
- **Testes contra um painel falso**, sem depender de lista real.
- **Revisões de lógica e de segurança antes de lançar**, com apoio de IA. Os erros encontrados são reproduzidos num teste, sempre
  que dá, antes da correção.

## Privacidade

[Política de privacidade](PRIVACIDADE.md): o app não tem anúncios, análise de uso nem servidor
próprio.

## Direitos

© Todos os direitos reservados. Este repositório é a vitrine do projeto; o código-fonte fica em um
repositório privado.
