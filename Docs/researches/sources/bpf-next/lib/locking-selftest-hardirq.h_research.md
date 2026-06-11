# Research: sources/bpf-next/lib/locking-selftest-hardirq.h

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest-hardirq.h`
- Purpose: macro shim selecting hardirq context helpers for the locking selftest generator.
- Important symbols/configuration: remaps `IRQ_ENABLE`, `IRQ_DISABLE`, `IRQ_ENTER`, `IRQ_EXIT` to hardirq variants.
- Dependencies/integration: included by `locking-selftest.c` via permutation-specific headers.
- Risks/study notes: no standalone logic; behavior comes entirely from macro composition order.
