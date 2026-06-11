# Research: sources/bpf-next/drivers/scsi/atari_scsi.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/atari_scsi.c`
- Purpose: Atari TT/Falcon NCR5380 driver with two hardware backends: TT uses native DMA, Falcon uses the shared ST-DMA engine plus lock arbitration and a bounce buffer for non-STRAM memory.
- Important symbols/config: macro hooks specialize the NCR5380 core; global DMA state tracks residuals, active transfers, dribble buffer, and original destination; module params (`setup_can_queue`, `setup_cmd_per_lun`, `setup_sg_tablesize`, `setup_hostid`, `setup_toshiba_delay`) override runtime defaults; `atari_scsi_dma_xfer_len()` contains the Falcon-specific block-vs-byte DMA heuristic.
- Dependencies/integration: depends heavily on Atari platform facilities (`atarihw`, `stdma`, `atari_stram`, NVRAM, platform IRQ resources) plus the generic NCR5380 core included from `NCR5380.h/.c`; probe chooses TT vs Falcon register accessors at runtime and registers a platform driver.
- Risks/study notes: the DMA path uses global state rather than per-host state, so the design assumes a single active controller context; Falcon DMA constraints are subtle and encoded as heuristics, especially for reads with unknown transfer lengths; the ST-DMA lock/unlock path is central to fairness and correctness, so `falcon_get_lock()`, `falcon_release_lock()`, and the interrupt handlers are the first places to study.
