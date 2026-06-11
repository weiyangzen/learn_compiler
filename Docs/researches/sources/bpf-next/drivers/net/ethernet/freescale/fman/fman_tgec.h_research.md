# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_tgec.h

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_tgec.h`
Purpose: minimal declaration surface for the 10G MAC backend. Important symbols: `tgec_initialization()` only. Dependencies/integration: selected from `mac.c`’s OF match table for `"fsl,fman-xgec"`. Risks/study notes: almost all operational detail is intentionally hidden in `fman_tgec.c`.
