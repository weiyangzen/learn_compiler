# Research: sources/bpf-next/arch/m68k/include/asm/mac_psc.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mac_psc.h`
Purpose: extensive reverse-engineered register map for the Apple Peripheral System Controller, especially DMA channels, interrupt-register banks, and sound DMA. Important symbols are PSC base/offset constants, the DMA register sets, sound-control/status offsets, global `psc`, and inline read/write helpers. Integration role is the MMIO contract for AV Mac peripherals such as Ethernet, SCC, floppy, SCSI, and sound. Risks/study notes: comments explicitly mark several fields as “mystery” or “suspected”; this is useful study material precisely because parts are inferred rather than vendor-documented.
