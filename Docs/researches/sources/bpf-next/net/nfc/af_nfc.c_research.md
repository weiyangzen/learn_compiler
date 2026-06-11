# Research: sources/bpf-next/net/nfc/af_nfc.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/af_nfc.c`
Registers `PF_NFC` and dispatches socket creation to protocol-specific NFC socket implementations. It is the NFC analogue of an address-family front door.

Key symbols: `proto_tab[]` indexed by `NFC_SOCKPROTO_MAX`, `proto_tab_lock`, `nfc_sock_create()`, `nfc_proto_register()`, `nfc_proto_unregister()`, and family registration via `af_nfc_init()` / `af_nfc_exit()`. `nfc_sock_create()` only permits `init_net`, so NFC sockets are not netns-aware here.

Dependencies/integration: depends on `struct nfc_protocol` from local NFC headers and standard socket family registration. Other NFC protocol modules must call `nfc_proto_register()` to populate `proto_tab`.

Risks/study notes: module refcounting around `proto_tab[proto]->owner` is explicit and easy to overlook. The `init_net` restriction is an exposed behavior choice, not just an implementation detail.
