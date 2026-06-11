# Research: sources/bpf-next/drivers/parisc/gsc.h

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/gsc.h`
- Purpose: private declarations for the GSC interrupt subsystem.
- Important symbols/config: register offsets `OFFSET_IRR/IMR/IPR/ICR/IAR`, `GSC_EIM_WIDTH`, `struct gsc_irq`, `struct gsc_asic`, and prototypes for allocation, assignment, fixup, and common setup functions.
- Dependencies: parisc hardware/device definitions and generic interrupt types.
- Integration role: shared header for `gsc.c`, `asp.c`, `lasi.c`, and any other GSC-ASIC drivers.
- Risks: `struct gsc_asic` stores mutable runtime state shared between generic and chip-specific code; no encapsulation beyond convention.
- Study notes: small but central; pair it with `gsc.c` first, then with the ASIC-specific files.
