# Research: sources/bpf-next/include/linux/processor.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/processor.h`
Purpose: generic busy-wait/spin-loop wrapper API layered over arch `cpu_relax()`. Symbols are `spin_begin`, `spin_cpu_relax`, `spin_end`, and `spin_until_cond(cond)` with default no-op wrappers unless arch overrides them. Integration is performance-sensitive low-level polling code; risk is misuse in long/locking loop bodies, which comments explicitly call out as semantically allowed but performance-hostile.
