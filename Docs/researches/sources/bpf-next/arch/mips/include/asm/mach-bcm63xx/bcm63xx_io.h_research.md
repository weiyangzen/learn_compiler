# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_io.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_io.h`
Purpose: defines BCM63xx physical windows and raw register-access macros. Important symbols are the PCI/PCMCIA base ranges, `BCM_REGS_VA`, `bcm_read*`/`bcm_write*`, `bcm_rset_*`, and convenience macros like `bcm_perf_readl`; it depends on `bcm63xx_regset_address()` from `bcm63xx_cpu.h` and integrates almost every BCM63xx low-level driver. Risks/study: these are direct volatile accesses with no barriers/accessor abstraction, so ordering/endian assumptions are implementation-critical.
