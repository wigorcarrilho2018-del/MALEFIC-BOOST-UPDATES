# MALEFIC BOOST — canal público de atualizações

Este repositório hospeda somente instaladores e notas de versão do MALEFIC BOOST.

## Publicação

Cada versão estável deve ser publicada como GitHub Release com tag no formato vMAJOR.MINOR.PATCH e o instalador MALEFIC_BOOST_Setup_MAJ.MIN.PAT.exe.

A aplicação consulta o controle de distribuição no Supabase e só aceita URLs de release deste repositório. Antes de habilitar uma atualização, publique o instalador e o manifesto, baixe novamente os assets e confira os dois SHA-256. Registre versão, URL e hash do instalador em public.malefic_runtime_control.

Não habilite o feed antes de validar instalação limpa, atualização sobre a versão anterior, inicialização, login, desinstalação e recuperação.

Não coloque chaves privadas, service_role, senhas ou dados de clientes neste repositório.