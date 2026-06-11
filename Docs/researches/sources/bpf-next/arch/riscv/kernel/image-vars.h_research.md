# Research: sources/bpf-next/arch/riscv/kernel/image-vars.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/image-vars.h`
- Purpose: linker-script aliases exposing selected kernel symbols to the EFI stub namespace.
- Important symbols: `__efistub__start`, `__efistub__start_kernel`, `__efistub__end`, `__efistub__edata`, `__efistub___init_text_end`, optional `__efistub_sysfb_primary_display`.
- Dependencies: included only from linker script context under `CONFIG_EFI`.
- Integration role: lets the EFI stub access position-independent-safe kernel/stub symbols without colliding with kernel namespace.
- Risks: comments warn only data or position-independent-safe text symbols should be aliased.
- Study notes: this is pure linker metadata, not C/assembly code flow.
