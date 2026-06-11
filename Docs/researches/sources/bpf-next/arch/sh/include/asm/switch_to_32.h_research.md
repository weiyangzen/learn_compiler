# Research: sources/bpf-next/arch/sh/include/asm/switch_to_32.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/switch_to_32.h`
- Purpose/key symbols: SH task context-switch macros and DSP save/restore helpers. `switch_to()` saves callee-saved regs, GBR/PR, stack pointer, next PC, optionally DSP state, and jumps through `__switch_to`.
- Dependencies/integration/risks: Tied tightly to `thread_struct` layout, SH calling convention, and optional DSP register file. Risk is extreme ABI sensitivity: register save order and stack shape must match low-level scheduler expectations.
