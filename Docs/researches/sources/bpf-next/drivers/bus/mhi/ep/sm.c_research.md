# Research: sources/bpf-next/drivers/bus/mhi/ep/sm.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/sm.c`
- Purpose: endpoint MHI state machine transitions and validation.
- Important symbols: `mhi_ep_check_mhi_state()`, `mhi_ep_set_mhi_state()`, `mhi_ep_set_m0_state()`, `mhi_ep_set_m3_state()`, `mhi_ep_set_ready_state()`.
- Dependencies/integration: uses MMIO status writes, endpoint event-sending helpers, and channel suspend/resume hooks.
- Risks/study notes: allowed transitions are intentionally narrow: `RESET->READY`, `READY/M3->M0`, `M0->M3`, plus `SYS_ERR` from anywhere. M1/M2 are explicitly unsupported. READY transition checks host-visible `MHISTATUS`, so host/endpoint register ownership assumptions matter.
