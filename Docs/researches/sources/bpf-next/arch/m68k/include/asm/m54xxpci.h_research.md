# Research: sources/bpf-next/arch/m68k/include/asm/m54xxpci.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m54xxpci.h`
Purpose: PCI host/arbiter register definitions for ColdFire 547x/548x. Important symbols are PCI config-space register addresses, DMA/FIFO window registers, `PCIGSCR_*`, `PCICAR_*`, `WXBTAR()`, `PCIIWCR_*`, arbiter macros `PACR_*`, and config-field helpers like `PCICR1_CL/LT`. Integration role is the low-level ABI for PCI host controller setup and config transactions. Risk/study note: this file is register-heavy and assumes `CONFIG_MBAR`; address-window macros deserve careful validation because they embed size/address packing rules.
