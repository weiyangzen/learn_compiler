# Research: sources/bpf-next/arch/x86/include/asm/frame.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/frame.h`
Provides frame-pointer-aware stack-frame and encoded-`pt_regs` helpers for asm/C, with 32-bit and 64-bit variants. It directly supports unwind reliability and exception-stack discovery; the encoded frame-pointer trick is subtle and only valid after the correct register-save macro sequence.
