# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_evm.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_evm.c`
- **Purpose/integration:** Host-interface/CA event manager. `mantis_hifevm_work()` interprets GPIF/CAM presence bits, signals EN50221 CAM insert/remove events, records smart-buffer completion state, and wakes CA waitqueues; `mantis_evmgr_init/exit()` hook this into PCMCIA and HIF layers.
- **Risks/study notes:** This file bridges interrupt-state captured in `mantis->gpif_status` with fresh register reads, so event ordering matters. CAM reset magic values (`0xdada0000`) are hardware-specific and effectively part of the ABI.
