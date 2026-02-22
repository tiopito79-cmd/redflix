# Guia de Instalação - Redflix TV Box

O aplicativo Android TV foi compilado com sucesso!
O arquivo APK está localizado na raiz deste projeto: **`redflix-tvbox.apk`**

## Launchers TV Box

O APK está configurado para aparecer nos launchers de TV Box:
- **LAUNCHER** — aparece em celulares e tablets
- **LEANBACK_LAUNCHER** — aparece na home da TV Box / Android TV (formato horizontal com banner)

O app usa `android:banner` para exibir o ícone retangular na grade do launcher da TV.

## Como instalar na TV Box / Android TV

### Opção 1: Via Pen Drive (USB)
1. Copie o arquivo `redflix-tvbox.apk` para um pen drive.
2. Conecte o pen drive na sua TV Box.
3. Use um gerenciador de arquivos na TV (ex: File Commander, X-plore) para localizar o APK.
4. Selecione o arquivo e clique em **Instalar**.
   - *Nota: Pode ser necessário permitir "Instalar de fontes desconhecidas" nas configurações de segurança da TV.*

### Opção 2: Via ADB (Rede ou USB)
Se você tiver o ADB configurado no seu computador e a TV em modo desenvolvedor:
1. Abra o terminal na pasta deste projeto.
2. Conecte-se à TV (se for via rede):
   ```powershell
   adb connect <IP_DA_SUA_TV>
   ```
3. Instale o APK:
   ```powershell
   adb install redflix-tvbox.apk
   ```

## Sobre esta versão
- Build otimizado para TV Box (modo tvbox).
- Suporte a controle remoto (D-Pad, Enter, Back, setas).
- Orientação landscape fixa.
- Versão de desenvolvimento (Debug).

## Gerar novo APK

Para gerar o APK novamente:
```bash
npm run build:tvbox
npx cap sync android
cd android && gradlew assembleDebug
```

Ou use o script: `build_apk.bat`
