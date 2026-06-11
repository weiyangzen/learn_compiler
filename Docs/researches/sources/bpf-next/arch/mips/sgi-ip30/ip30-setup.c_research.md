# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-setup.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-setup.c`
- Purpose: IP30 miscellaneous platform setup, especially memory visibility beyond the first PROM-reported 1GB and per-CPU timing init.
- Key symbols: global `heart_regs`, `ip30_mem_init()`, `ip30_cpu_time_init()`, `ip30_per_cpu_init()`, `plat_mem_setup()`.
- Dependencies/integration: reads HEART memory-bank config to free memory beyond PROM’s limited view, calibrates `mips_hpt_frequency` against HEART count, optionally registers SMP ops, and sets the I/O port base.
- Risks/study notes: the memory path uses `memblock_phys_free()` rather than explicit `memblock_add()`, so it assumes PROM already described the lower region correctly. `PROM_FLAG_DONT_FREE_TEMP` is required here to avoid an init hang per the comment.
