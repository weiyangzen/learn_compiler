# Research: sources/bpf-next/net/tls/tls_toe.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/tls_toe.c`
- Purpose: integrates TLS TOE-style full hardware record offload devices into the TLS ULP.
- Important symbols/config: global `device_list`, `tls_toe_bypass()`, `tls_toe_hash()`, `tls_toe_unhash()`, and custom destructor `tls_toe_sk_destruct()`.
- Dependencies: `struct tls_toe_device` callbacks from `<net/tls_toe.h>`, `tls_ctx_create()`, and proto hooks installed in `tls_main.c` under `CONFIG_TLS_TOE`.
- Integration role: early-bypass path in `tls_init()`; if a TOE device claims the socket, both TX and RX config become `TLS_HW_RECORD` and normal SW/HW setup is skipped.
- Risks: device list iteration uses spinlock plus `kref` handoff; destructor replacement must restore/finalize context exactly once. Hash/unhash errors trigger cleanup across all registered devices.
- Study notes: this is a narrow extension seam, not the main kTLS path. Read together with `build_protos()` entries for `TLS_HW_RECORD`.
