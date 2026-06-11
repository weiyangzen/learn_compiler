# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_mmio.c`
- Purpose: wraps the modem scratchpad/MMIO region: validates boot stage, reads chip info/version/capabilities, exposes execution/IPC state, and writes PSI/context/AP-window fields.
- Important symbols: MMIO offset constants, `ipc_mmio_init`, `ipc_mmio_get_exec_stage`, `ipc_mmio_get_ipc_state`, `ipc_mmio_config`, `ipc_mmio_set_psi_addr_and_size`, `ipc_mmio_update_cp_capability`.
- Dependencies/integration: consumed by IMEM init, flash bootstrap, protocol shared-memory setup, and capability-based MUX configuration; `ipc_mmio_update_cp_capability()` selects `MUX_AGGREGATION` vs `MUX_LITE`.
- Risks: boot-time validity depends on polling a magic execution stage and exact chip-info size `60`; offset definitions are hard-coded ABI, so hardware revisions would break early init here.
- Study notes: this file is the hardware contract summary; read it first when reasoning about boot phases, capability negotiation, or PSI handoff.
