# Research: sources/bpf-next/net/rxrpc/rxgk_app.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/rxgk_app.c`
- Purpose: provides application-specific RxGK token handling for the default YFS format. `rxgk_yfs_decode_ticket()` converts a decrypted ticket into the payload layout expected by `key_type_rxrpc`, and `rxgk_extract_token()` decrypts the outer token container using a server secret and then delegates ticket decoding.
- Integration/risk/study: depends on server-key lookup, skb bit-copying, token-cipher setup, and key instantiation. The code is pointer-arithmetic-heavy and has TODOs about using socket credentials/ownership rather than `current_cred()`, so auditability and privilege context are obvious study points.
