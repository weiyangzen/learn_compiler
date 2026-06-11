# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/memory.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/memory.json`
This file defines broader memory and latency events for Neoverse V3, beyond cache/TLB specifics. Key symbols include `MEM_ACCESS`, `REMOTE_ACCESS`, alignment-latency counters, MTE tag-check counters, and outstanding-per-cycle events like `INST_FETCH_PERCYC` and `MEM_ACCESS_RD_PERCYC`. It integrates as the top-level memory-behavior layer and feeds bandwidth/latency-style studies; the main risk is that several counters are “transactions issued” or “outstanding per cycle,” which are not the same thing as completed accesses.
