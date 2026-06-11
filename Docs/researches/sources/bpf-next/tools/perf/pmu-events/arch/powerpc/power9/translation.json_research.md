# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/translation.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/translation.json`
Purpose: another POWER9 event table, focused heavily on instruction/data translation, cache sourcing, LSU/completion behavior, and marked-instruction timing despite the broader filename. Important symbols include many `PM_IPTEG_*`/`PM_DPTEG_*` entries for page-table entry fetch origin, `PM_CMPLU_STALL_*` stall causes, and a few baseline counters such as `PM_CYC`. Integration depends on stable event names because metric/config consumers will reference these strings directly. Risks/study notes: the file mixes translation, cache, stall, and completion concepts, so the filename understates scope; there are visible description typos, which means names/codes are safer than prose when tracing semantics.
