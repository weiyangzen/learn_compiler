# Research: sources/bpf-next/tools/perf/arch/x86/util/topdown.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/topdown.h`
- Purpose: declares the x86 topdown helper API.
- Important symbols/configuration: feature probe, event classifiers, and `topdown_insert_slots_event()`.
- Dependencies/integration/risks: header is straightforward; mismatch risk is mainly prototype drift against `topdown.c`.
