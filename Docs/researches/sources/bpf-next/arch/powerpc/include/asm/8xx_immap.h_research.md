# Research: sources/bpf-next/arch/powerpc/include/asm/8xx_immap.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/8xx_immap.h`
Purpose: Register-map header for MPC8xx internal memory layout and related bitfield constants.

Important symbols/configuration: Large set of packed-ish C structs (`sysconf8xx_t`, `memctl8xx_t`, `sit8xx_t`, `cpm8xx_t`, `immap_t`, etc.) plus register bit macros like `BR_*`, `OR_*`, timer flags, `KAPWR_KEY`. Global `extern immap_t __iomem *mpc8xx_immr`.

Dependencies: Kernel-only, relies on PowerPC integer typedefs and MMIO conventions.

Integration role: Hardware ABI contract for low-level 8xx platform code accessing memory controller, CPM, FEC, timers, PCMCIA, I/O ports, and on-chip peripherals via C struct offsets.

Risks: Struct layout is the ABI here; padding arrays (`res*`) must match silicon manuals exactly. Type choices like `uint`, `ushort`, `u_char` are legacy and architecture-specific. Any accidental packing/alignment change would be catastrophic.

Study notes: Treat this as a memory-map schema, not generic code. The reserved fields are as important as named registers.
