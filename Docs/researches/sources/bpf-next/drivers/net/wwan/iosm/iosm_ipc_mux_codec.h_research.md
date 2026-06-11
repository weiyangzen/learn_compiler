# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mux_codec.h`
- Purpose: declares MUX codec constants, wire-format headers, thresholds, and codec entrypoints.
- Important symbols: signatures like `IOSM_AGGR_MUX_SIG_ADBH`, thresholds such as `IPC_MEM_MUX_UL_FLOWCTRL_LOW_B` / `_HIGH_B`, `struct mux_cmdh`, `struct mux_acbh`, `struct mux_adbh`, `struct mux_adgh`, `struct ipc_mem_lite_gen_tbl`.
- Dependencies/integration: consumed by both control and codec implementations; these definitions describe the exact over-the-wire framing for both lite and aggregation protocols.
- Risks/study notes: protocol signatures and threshold constants are central to interoperability and throughput behavior; changing them would alter on-wire semantics or backpressure behavior, not just local implementation details.
