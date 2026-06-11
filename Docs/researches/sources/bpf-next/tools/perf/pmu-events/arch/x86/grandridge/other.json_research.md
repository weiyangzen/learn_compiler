# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/other.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/other.json`
Very small miscellaneous file: a deprecated `LBR_INSERTS.ANY` alias and `OCR.STREAMING_WR.ANY_RESPONSE`. It integrates with `pipeline.json`’s `MISC_RETIRED.LBR_INSERTS` alias and the broader OCR namespace; risk is mostly duplicate naming plus the offcore event’s dependence on correct MSR configuration.
