# Research: sources/bpf-next/arch/arm/kernel/signal.h

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/signal.h`
- Purpose: local signal-frame layout declarations shared by ARM signal code and assembler snippets.
- Important symbols/config: `struct sigframe`, `struct rt_sigframe`, `get_signal_page()`.
- Dependencies: `asm/ucontext.h` and generic `siginfo`.
- Integration role: defines the in-memory user stack objects used by `signal.c` and offset consumers in assembly.
- Risks: tiny header but ABI-critical; layout changes would ripple into `sigreturn_codes.S`.
- Study notes: `rt_sigframe` simply prefixes a `siginfo` to the legacy `sigframe`.
