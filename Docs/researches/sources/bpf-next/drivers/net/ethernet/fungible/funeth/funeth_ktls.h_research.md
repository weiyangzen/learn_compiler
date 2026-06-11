# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ktls.h`
Purpose: kTLS offload interface header with feature-gated stubs.

Important symbols/configuration:
- `struct fun_ktls_tx_ctx { __be64 tlsid; u32 next_seq; }`
- Real prototypes when `CONFIG_TLS_DEVICE` is enabled:
  - `fun_ktls_init()`
  - `fun_ktls_cleanup()`
- Stubbed inline no-op versions otherwise.

Dependencies:
- `<net/tls.h>` and forward declaration of `struct funeth_priv`.

Integration role:
- Allows the main driver and TX path to compile regardless of TLS device support.
- Encodes per-socket driver context stored by the kernel TLS framework.

Risks:
- Stub signature mismatch: the disabled-config `fun_ktls_init()` is `void`, while the enabled version returns `int`. The visible call site ignores the return value, so it works here, but this asymmetry is easy to misuse elsewhere.

Study notes:
- The header is intentionally minimal; the real semantics live in `funeth_ktls.c` and TX handling.
