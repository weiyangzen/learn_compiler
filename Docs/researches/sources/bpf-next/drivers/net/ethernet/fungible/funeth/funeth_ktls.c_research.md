# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.c

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.c`
Purpose: optional TX kTLS offload implementation for `funeth`, driven through admin commands.

Important symbols/configuration:
- `fun_admin_ktls_create()` allocates a firmware kTLS resource keyed by port id.
- `fun_ktls_add()` supports only `TLS_OFFLOAD_CTX_DIR_TX`, only TLS 1.2, and only `TLS_CIPHER_AES_GCM_128`.
- `fun_ktls_del()` removes an offload context with `FUN_KTLS_MODIFY_REMOVE`.
- `fun_ktls_resync()` updates TCP sequence / record sequence state.
- `fun_ktls_ops` populates `tlsdev_ops`.
- `fun_ktls_init()` enables `NETIF_F_HW_TLS_TX`.
- `fun_ktls_cleanup()` destroys the firmware resource if present.

Dependencies:
- `funeth.h` for admin command structures/opcodes and resource destroy helpers.
- `funeth_ktls.h` for per-socket driver context shape.
- Linux TLS device offload APIs: `tls_driver_ctx()`, `__tls_driver_ctx()`, `tlsdev_ops`.

Integration role:
- Hooks into netdev initialization from `funeth_main.c`.
- Supplies the TX datapath with hardware TLS context ids used later in `funeth_tx.c`.

Risks:
- Narrow support matrix: non-TX, non-TLS1.2, or non-AES-GCM-128 workloads fall back to unsupported.
- `fun_ktls_del()` ignores admin command failure.
- Sensitive crypto material is copied into request structs; `fun_ktls_add()` explicitly wipes the request after submit, which is good and worth preserving.

Study notes:
- Pair with `fun_tls_tx()` / descriptor emission in `funeth_tx.c` to understand when a packet uses HW TLS versus software fallback.
