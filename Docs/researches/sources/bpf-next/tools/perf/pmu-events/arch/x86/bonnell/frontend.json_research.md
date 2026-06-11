# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/frontend.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/frontend.json`
- Purpose: Bonnell front-end PMU definitions for fetch, icache, decode, and micro-sequencer activity.
- Important symbols/configuration: `BACLEARS.ANY`, `ICACHE.{ACCESSES,HIT,MISSES}`, `DECODE_STALL.*`, `MACRO_INSTS.*`, and `UOPS.MS_CYCLES`. All are limited to the two generic counters.
- Dependencies: standard perf event parsing only.
- Integration role: provides the Bonnell front-end stall and fetch observability needed for pipeline diagnosis.
- Risks: some event families measure cycles, others instructions, others decoded macro-instructions or MS-issued uops; mixing them without normalization is error-prone.
- Study notes: small file, but it covers the main Bonnell front-end states: fetch quality, decode backpressure, and microcode-sequencer use.
