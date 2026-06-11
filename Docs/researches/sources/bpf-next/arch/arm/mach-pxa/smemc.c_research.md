# Research: sources/bpf-next/arch/arm/mach-pxa/smemc.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/smemc.c`
Handles PXA3xx static memory controller save/restore via `syscore` suspend hooks and exposes `pxa3xx_smemc_get_memclkdiv()` from `MEMCLKCFG`. It depends on raw MMIO register access and CPU detection (`cpu_is_pxa3xx()`); important risk is that the magic `CSMSADRCFG=0x2` requirement is underdocumented and must remain paired with resume restore.
