# Research: sources/bpf-next/arch/riscv/include/asm/soc.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/soc.h`
SoC early-init registration API using linker tables. `SOC_EARLY_INIT_DECLARE` emits `of_device_id` records into `__soc_early_init_table`, and `soc_early_init()` walks them. Integration role is board/SoC-specific early hooks before fuller driver init.
