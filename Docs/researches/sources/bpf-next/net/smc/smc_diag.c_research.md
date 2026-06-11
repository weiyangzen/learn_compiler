# Research: sources/bpf-next/net/smc/smc_diag.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_diag.c`
Purpose: implements `SOCK_DIAG` dumping for AF_SMC sockets, exposing socket basics plus optional SMC transport internals.

Important symbols/config:
- `smc_diag_msg_common_fill` copies address/port/cookie data from the fallback CLC socket.
- `__smc_diag_dump` emits base `smc_diag_msg`, `SMC_DIAG_FALLBACK`, and optional `SMC_DIAG_CONNINFO`, `SMC_DIAG_LGRINFO`, `SMC_DIAG_DMBINFO`.
- `smc_diag_dump_proto` walks `prot->h.smc_hash->ht` for IPv4/IPv6 SMC proto tables.
- Registration via `sock_diag_register` in `smc_diag_init`.

Dependencies/integration:
- Depends on `smc_core.h` for link-group validity checks and formatting helpers, and on `smc_ism.h` for SMC-D GID extraction.
- Reads live socket state directly, so it is an observability layer over the in-kernel transport objects.

Risks:
- Dumps internal cursor/control fields verbatim; tooling interpreting them needs protocol knowledge.
- Hash walk is protected by `prot->h.smc_hash->lock`, but the dump reads nested transport objects that may change concurrently.

Study notes:
- Useful for mapping user-visible socket state to transport mode: fallback TCP vs SMC-R vs SMC-D.
- `SMC_DIAG_CONNINFO` is the richest per-connection snapshot in this subset.
