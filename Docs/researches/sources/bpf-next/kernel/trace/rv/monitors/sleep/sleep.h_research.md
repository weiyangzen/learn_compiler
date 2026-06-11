# Research: sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.h`
Purpose/integration: generated Buchi automaton implementing the RT sleep property over a large atom set.  
Symbols/config/deps: defines 19 atoms covering sleep/wake causes, syscall classes, kernel-thread exemptions, and RT-mutex blocking; 8 Buchi states (`S0`-`S7`) encode allowed/violating progress. `ltl_start()` and `ltl_possible_next_states()` build transitions from derived boolean formulas (`val*`).  
Risks/study notes: this is intentionally machine-generated and dense; study it by grouping atoms into policy families rather than following raw `valNN` temporaries. Acceptance semantics depend on the LTL engine, so state names are opaque.
