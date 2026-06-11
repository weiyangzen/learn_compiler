# Research: sources/bpf-next/arch/m68k/kernel/ints.h

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/ints.h`
- Minimal local header exposing `handle_badint()` to assembly/C users.
- Dependency surface is intentionally tiny: only `struct pt_regs` forward declaration and `asmlinkage`.
- Study note: this header is ABI glue for interrupt entry code, not a policy interface.
