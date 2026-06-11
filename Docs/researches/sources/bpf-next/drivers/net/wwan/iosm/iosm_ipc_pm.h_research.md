# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.h`
- Purpose: defines PM doorbell macros, host/device PM enums, condition bitfield, PM object state, and PM APIs.
- Important symbols: `ipc_cp_irq_sleep_control`, `ipc_cp_irq_hpda_update`, `enum ipc_mem_host_pm_state`, `enum ipc_mem_dev_pm_state`, `union ipc_pm_cond`, `struct iosm_pm`.
- Dependencies/integration: shared by protocol and PCIe layers; doorbell IRQ numbers come from protocol header.
- Risks/study notes: this header documents the expected state machines well; use it as the legend when reading PM transitions in `pm.c`.
