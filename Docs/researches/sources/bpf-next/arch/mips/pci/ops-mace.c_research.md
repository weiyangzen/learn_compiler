# Research: sources/bpf-next/arch/mips/pci/ops-mace.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-mace.c`
- Purpose: SGI MACE PCI config-space accessors for IP32/O2.
- Key symbols/config: `mkaddr()` composes bus/devfn/reg; reads temporarily disable master-abort interrupts, access endian-swizzled byte/word lanes through `mace->pci.config_data`, acknowledge aborts, and fake one SCSI “ultra” bit in register `0x40`.
- Dependencies/integration: depends entirely on the global `mace` bridge registers from `<asm/ip32/mace.h>`.
- Risks/study notes: byte/word lane reversal is hardware-specific. The synthetic SCSI capability bit means config reads are not always literal hardware state.
