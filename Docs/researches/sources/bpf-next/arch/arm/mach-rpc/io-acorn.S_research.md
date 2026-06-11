# Research: sources/bpf-next/arch/arm/mach-rpc/io-acorn.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/io-acorn.S`
Stubs `insl`/`outsl` with a warning printk because those port I/O primitives are unsupported on Acorn machines. Integration role is defensive compatibility for code that might otherwise link them.
