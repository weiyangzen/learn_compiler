# Research: sources/bpf-next/drivers/dma/fsl_raid.h

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl_raid.h`
- Purpose: hardware-format and driver-private definitions for the Freescale RAID Engine.
- Important symbols: register block structs `fsl_re_ctrl`, `fsl_re_chan_cfg`; descriptor structs `fsl_re_hw_desc`, `fsl_re_cmpnd_frame`, `fsl_re_move_cdb`, `fsl_re_xor_cdb`, `fsl_re_pq_cdb`; driver state structs `fsl_re_drv_private`, `fsl_re_chan`, `fsl_re_desc`.
- Dependencies/integration: consumed directly by `fsl_raid.c`; defines the command opcodes, compound-frame sizing/alignment, ring geometry, and job-ring register semantics that govern the driver’s on-wire/on-hardware format.
- Risks/study notes: frame/CDB sizing macros (`FSL_RE_CF_DESC_SIZE`, `FSL_RE_CF_CDB_SIZE`) are derived from worst-case source counts and alignment assumptions, so any future source-count expansion would require synchronized ABI changes. This file mixes hardware register layout, command encoding, and software queue state in one place, which makes it the best starting point for reverse-mapping driver behavior.
