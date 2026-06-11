# Research: sources/bpf-next/arch/mips/include/asm/floppy.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/floppy.h`
- Purpose: MIPS-specific glue for the generic floppy driver.
- Important symbols/config: `fd_cacheflush()` uses `dma_cache_wback_inv`, `MAX_BUFFER_SECTORS`, `FLOPPY{0,1}_TYPE`, `FDC1`, `N_FDC`, `N_DRIVE`, then includes generic `<floppy.h>`.
- Dependencies/integration/risk: depends on platform callbacks like `fd_drive_type()`/`fd_getfdaddr1()` supplied elsewhere. Risk is stale machine assumptions; comments note CMOS-based probing is not valid on MIPS.
