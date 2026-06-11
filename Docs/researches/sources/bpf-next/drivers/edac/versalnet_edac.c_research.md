# Research: sources/bpf-next/drivers/edac/versalnet_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/versalnet_edac.c`
- Purpose: AMD Versal NET DDRMC5 EDAC driver that receives error telemetry over RPMsg from an R5 remote processor, queries DDR configuration via MCDI/CDX protocol, registers up to 8 EDAC MC instances, and escalates UE pages to `memory_failure()`.
- Important symbols/config: `struct mc_priv` holds global shared state for all controllers plus RPMsg/MCDI handles; `setup_mcdi()` populates per-controller `adec[]`; `rpmsg_cb()` is the central message parser and distinguishes MCDI responses from error payloads; `init_one_mc()` creates a synthetic device and `mem_ctl_info` per enabled controller.
- Dependencies/integration: depends on remoteproc boot/shutdown, RPMsg endpoint creation, `cdx_mcdi` RPC transport, RAS non-standard event logging, EDAC core, and optional page poisoning via `memory_failure()`. It is not reading DDRMC registers directly; firmware supplies register snapshots.
- Risks: `mc_priv` is shared across all controllers, but `priv->dwidth` is a single field overwritten during `init_one_mc()`, so address conversion for mixed-width controllers would be suspect. Message reassembly uses global `part_len`/`regs[]` state and assumes serialized delivery. `driver_data` is stored in a global RPMsg ID table entry, so multiple instances would not isolate state.
- Study notes: this is architecturally different from other EDAC drivers: transport/protocol handling is as important as ECC decoding. `convert_to_physical()` is the key study target for MC5 decoder semantics.
