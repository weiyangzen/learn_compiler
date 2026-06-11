# Research: sources/bpf-next/arch/powerpc/include/asm/hydra.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/hydra.h`
- Purpose: memory-map and interrupt-source definitions for Apple “Hydra” Mac I/O.
- Important symbols: `struct Hydra` full register/device layout, global `Hydra` MMIO pointer, `HYDRA_FC_*` feature-control bits, `HYDRA_INT_*` interrupt source numbers.
- Dependencies/integration: used by Macintosh platform code interacting with DBDMA, SCC, SCSI, VIA, ADB, and OpenPIC blocks.
- Risks/study notes: struct layout is hardware-address-map documentation; padding fields are semantically significant for offsets.
