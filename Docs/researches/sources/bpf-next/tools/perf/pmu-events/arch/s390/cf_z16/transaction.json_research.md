# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/transaction.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z16/transaction.json`
Purpose: z16 derived metrics file with explicit presence guards. Important symbols are familiar metric names (`transaction`, `cpi`, `l2p`, `memp`, `tlb_miss`, etc.) but expressions now use `if has_event(...) else 0`, and source-percentage formulas reference the new z16 `DCW_*`/`ICW_*` families. Integration role is safer perf metric evaluation across partial event availability. Risks/study notes: this is the first visible s390 transaction file hardened against missing events; it still assumes denominators are meaningful when the event exists.
