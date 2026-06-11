# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cnxk.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cnxk.c`
Purpose: CNXK VF hardware backend, parallel to the CN93 implementation with CNXK-specific queue/interrupt programming. Key symbols/config: `octep_vf_setup_oq_regs_cnxk()` adds OQ watermark programming and base-address verification retry logic; the rest of the ops table mirrors reset/setup/interrupt/read-index behavior and is installed by `octep_vf_device_setup_cnxk()`. Dependencies/integration: uses `octep_vf_regs_cnxk.h` and the shared VF config/queue abstractions from `octep_vf_main.h`. Risks/study notes: OQ setup has a timed retry loop and distinct `-EFAULT`/`-EAGAIN` exits, so failure handling around SLIST base address programming is a chip-specific point to study.
