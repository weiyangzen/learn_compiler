# Research: sources/bpf-next/arch/sparc/include/uapi/asm/signal.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/signal.h`
Purpose: SPARC signal-numbering, subcode, signal-set, and sigaction UAPI. Important symbols: SunOS-compatible signal values/subsignals, `_NSIG` selection logic, `__new_sigset_t`, `sigstack`, `stack_t`, SPARC `SA_*` mappings, and user-visible sigaction layouts. Integration/risk/study: this is a dense compatibility header; signal numbering diverges from many other Linux arches, and 32-vs-64-bit `_NSIG_BPW` affects mask layout.
