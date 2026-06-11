# Research: sources/bpf-next/arch/sparc/include/asm/floppy_64.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/floppy_64.h`
Purpose: SPARC64 floppy adaptation for both SBUS pseudo-DMA and PCI/EBUS DMA-backed controllers. Important symbols: `sun_fdops`, pseudo-DMA globals, `sparc_floppy_irq()`, EBUS DMA state, PCI broken-drive workarounds, `sun_pci_fd_test_drive()`, `sun_floppy_init()`. Dependencies: OF/platform devices, DMA API, EBUS DMA API, auxio, NS87303 config, generic floppy globals/callbacks. Integration role: complex bridge between generic floppy core and diverse SPARC64 hardware topologies. Risks/study notes: high complexity and much mutable global state; notable hardware-specific hacks include broken connector handling and optional drive swapping. One visible bug risk: the SBUS path checks `prop` but compares uninitialized `state` instead of `prop`.
