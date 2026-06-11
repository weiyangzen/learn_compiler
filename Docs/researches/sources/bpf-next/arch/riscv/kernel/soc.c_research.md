# Research: sources/bpf-next/arch/riscv/kernel/soc.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/soc.c`
Very early SoC hook dispatcher. `soc_early_init()` walks the linker-collected `__soc_early_init_table`, matches the root DT compatible string against each `of_device_id`, and calls the associated early init function.

It runs before normal DT parsing and before device-driver init. Integration role is narrowly scoped platform-specific bring-up. Risk is that it assumes a valid `dtb_early_va` and only checks the root node compatibility.
