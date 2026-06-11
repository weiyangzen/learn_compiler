# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/frontend.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/frontend.json`
- Purpose: Goldmont front-end PMU aliases for branch address clears, decode restrictions, I-cache references/hits/misses, and microcode sequencer entry.
- Important symbols/configuration: `BACLEARS.*` all share `EventCode 0xE6` with subtype `UMask`s; `DECODE_RESTRICTION.PREDECODE_WRONG` captures predecode length prediction failures; `ICACHE.{ACCESSES,HIT,MISSES}` are all on `0x80`; `MS_DECODED.MS_ENTRY` counts microcode sequencer starts.
- Dependencies: standard core PMU JSON schema only.
- Integration role: frontend-focused complement to cache/other files, providing visibility into fetch/decode quality and pathological paths such as microcoded flows.
- Risks: the I-cache events explicitly count differently than Silvermont-based processors, so cross-microarchitecture comparisons are unsafe without normalization. `MS_DECODED.MS_ENTRY` counts starts, not microcode uops, which is easy to misread.
- Study notes: this file pairs naturally with Goldmont `other.json`: frontend.json identifies fetch/decode causes, while other.json provides aggregate fetch-stall symptoms.
