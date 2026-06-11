# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/virtual-memory.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/clearwaterforest/virtual-memory.json`
- Purpose: minimal Clearwater Forest virtual-memory file exposing completed page walks for load, store, and instruction TLB misses.
- Important symbols/config: three events only, each on counters `0..7`, using the same classic x86 encodings as older cores: `0x08/0xe` for DTLB load walks, `0x49/0xe` for DTLB store walks, and `0x85/0xe` for ITLB walks.
- Dependencies/integration: standard core PMU parsing; no auxiliary MSRs or counter masks are needed here.
- Integration role: provides a trimmed VM/TLB view for this platform, enough to measure total completed walks by access type without the richer breakdowns seen in the Cascade Lake X file.
- Risks: intentionally sparse; there is no STLB-hit, active/pending, huge-page split, or flush visibility in the visible file, so analyses needing that detail must come from elsewhere.
- Study notes: this file looks like a reduced subset of the older virtual-memory taxonomy, preserving only the high-signal completed-walk counters.
