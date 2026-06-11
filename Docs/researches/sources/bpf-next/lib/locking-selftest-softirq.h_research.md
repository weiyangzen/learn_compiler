# Research: sources/bpf-next/lib/locking-selftest-softirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-softirq.h`
- Purpose: macro shim selecting softirq context helpers for the locking selftest generator.
- Important symbols/configuration: remaps `IRQ_DISABLE`, `IRQ_ENABLE`, `IRQ_ENTER`, `IRQ_EXIT` to softirq variants.
- Dependencies/integration: paired with spin/rwlock composition headers for non-RT irq-safety permutations.
- Risks/study notes: no runtime logic; all effects are via preprocessor substitution.
