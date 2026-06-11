# Research: sources/bpf-next/arch/sparc/lib/strlen.S

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/lib/strlen.S`
Hand-optimized `strlen` for 32-bit-style word scanning on SPARC, using `LO_MAGIC`/`HI_MAGIC` zero-byte detection after byte-aligning the pointer. `<asm/asm.h>` supplies branch-macro wrappers like `BRANCH32` and `BRANCH_REG_ZERO`, which hide ISA differences.

This is a hot-path libc primitive exported to the kernel. Risks are the magic-constant detection idiom, delay-slot-heavy control flow, and assumptions around 4-byte aligned loads after the prologue.
