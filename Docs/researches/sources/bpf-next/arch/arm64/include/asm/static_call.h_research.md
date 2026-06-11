# Research: sources/bpf-next/arch/arm64/include/asm/static_call.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/static_call.h`
Purpose: arm64 static-call trampoline code generation. The trampolines live in `.static_call.text`, start with BTI C, load the target from `.rodata`, and branch via `x16`; null/ret0 variants point at `__static_call_return0`. Risk: this is part of runtime patching/call ABI and depends on code/data section layout.
