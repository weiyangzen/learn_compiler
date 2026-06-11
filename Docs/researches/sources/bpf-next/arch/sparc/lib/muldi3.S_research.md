# Research: sources/bpf-next/arch/sparc/lib/muldi3.S

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/lib/muldi3.S`
Implements exported helper `__muldi3`, the classic libgcc-style 64-bit multiply for 32-bit SPARC. It uses `%y` plus a long `mulscc` chain to build one partial product, then combines it with `umul` cross-products.

This is compiler-runtime plumbing rather than general kernel logic. Risk is mostly maintenance: correctness depends on SPARC multiply/`%y` behavior, register-window save/restore conventions, and understanding operand layout across `%i0`..`%i3`.
