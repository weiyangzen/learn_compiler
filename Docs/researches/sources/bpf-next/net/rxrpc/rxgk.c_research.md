# Research: sources/bpf-next/net/rxrpc/rxgk.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxgk.c`
- Purpose: implements YFS RxGK security end to end. It parses server-key descriptions, manages rolling per-connection transport-key contexts (`rxgk_get_key()`/`rxgk_rekey()`), allocates and secures tx buffers for PLAIN/AUTH/ENCRYPT modes, verifies incoming packets, and builds/parses RxGK CHALLENGE/RESPONSE messages with optional appdata.
- Integration/risk/study: depends on crypto_krb5, the key subsystem, RxGK KDF/helpers, OOB challenge delivery, and connection security locks. Major risk areas are rekey window management, XDR/authenticator packing, and the split between temporary crypto errors that should suppress aborts versus protocol errors that must abort; the `rxgk_yfs` ops table is the integration point consumed by `security.c`.
