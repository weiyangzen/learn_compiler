# Research: sources/bpf-next/arch/m68k/kernel/signal.h

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/signal.h`
- Declares the C handlers used by signal/trap return paths.
- Important symbols: `do_notify_resume`, `do_sigreturn`, `do_rt_sigreturn`.
- Study note: assembly entry code depends on these exact signatures.
