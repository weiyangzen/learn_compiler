# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/common-and-microarch.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/common-and-microarch.json`
This is the central arm64 event dictionary mapping common and microarchitectural `EventName`s to numeric `EventCode`s and descriptions. It defines the shared namespace used by many per-core JSON files, covering baseline architectural events (`CPU_CYCLES`, `INST_RETIRED`), SPE counters, extended stall/cache/TLB events, SVE/FP classes, and many high-numbered vendor-style common encodings. It integrates as the canonical dependency for `ArchStdEvent` resolution across the subtree; risks are namespace complexity and maintenance drift, because the file mixes standard, extended, and pseudo-common events, includes near-duplicates/aliases, and has several obvious copy-edit inconsistencies that make exact-name matching important.
