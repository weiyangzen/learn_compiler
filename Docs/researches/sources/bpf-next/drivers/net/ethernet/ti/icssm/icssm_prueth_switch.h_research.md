# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_prueth_switch.h`
- Public switch-mode interface for the ICSSM driver subset.
- Important symbols: declarations for STP state setters/getters, FDB init/add/del/learn/purge helpers, switch-mode queue table `sw_queue_infos`, host/port configuration, PRU boot/shutdown, and switchdev notifier registration.
- Dependencies: includes `icssm_prueth.h`, `icssm_prueth_fdb_tbl.h`, and `icssm_switchdev.h`.
- Integration role: separates the switch-specific implementation from the common PRU Ethernet core.
- Risks/study notes: this header exposes firmware-layout-dependent queue metadata (`sw_queue_infos`) directly, so users must stay aligned with `NUM_QUEUES`/offset definitions.
