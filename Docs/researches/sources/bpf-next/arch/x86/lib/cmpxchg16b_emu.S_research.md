# Research: sources/bpf-next/arch/x86/lib/cmpxchg16b_emu.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/cmpxchg16b_emu.S`
Emulates `cmpxchg16b` on percpu memory (`%gs:(%rsi)`) by disabling interrupts, comparing 128-bit old value, conditionally storing the new pair, and reporting success via ZF in saved flags. Only exported symbol here is `this_cpu_cmpxchg16b_emu`; comments explicitly state no `LOCK` semantics and NMI-unsafety. Integration role is percpu fallback machinery where hardware `cmpxchg16b` is unavailable or avoided. Risk is architectural: correctness is limited to local interrupt exclusion, not full atomicity against NMIs or other agents.
