# Research: sources/bpf-next/arch/powerpc/perf/power7-events-list.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power7-events-list.h`
Purpose: macro-expanded catalog of POWER7 raw PMU events used both for enum generation and sysfs event attribute generation.
Key symbols/config: repeated `EVENT(name, code)` entries; notable classes include generic perf events, marked events, LSU/L2/L3/cache/TLB/branch events, and run-state variants.
Dependencies/integration: intended to be included multiple times with different `EVENT` macro definitions; consumed by `power7-pmu.c` for enum values, attribute definitions, and event lists.
Risks/study notes: this file is pure data, but name/code mismatches would silently poison user-visible ABI and PMU setup; inclusion discipline matters because the file assumes `EVENT` is predefined.
