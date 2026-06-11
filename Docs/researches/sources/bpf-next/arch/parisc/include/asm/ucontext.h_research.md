# Research: sources/bpf-next/arch/parisc/include/asm/ucontext.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/ucontext.h`
Purpose: user-visible signal/ucontext container.

Important symbols/configuration:
- `struct ucontext` contains flags, link, `stack_t`, `sigcontext`, and `sigset_t`.

Dependencies/integration:
- Couples `sigcontext` and signal-stack types for signal delivery/return ABI.

Risks/study notes:
- Layout is user ABI; changing field order would break signal frame compatibility.
