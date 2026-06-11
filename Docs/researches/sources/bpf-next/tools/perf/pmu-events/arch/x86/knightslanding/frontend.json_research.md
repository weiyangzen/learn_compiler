# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/frontend.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/frontend.json`
- Purpose: captures front-end behavior around branch resteers, icache activity, and micro-sequencer entry.
- Important symbols/configuration: `BACLEARS.{ALL,COND,RETURN}` share `EventCode` `0xE6`; `ICACHE.{ACCESSES,HIT,MISSES}` share `EventCode` `0x80`; `MS_DECODED.MS_ENTRY` uses `0xE7/0x1`. All are on counters `0,1`.
- Dependencies: uses the generic core counters and pairs naturally with stall/cycle events from `pipeline.json`.
- Integration role: provides the front-end half of bottleneck analysis: branch recovery pressure, icache effectiveness, and decode fallback into MSROM.
- Risks: `ICACHE.MISSES` is event-count based, not stall-time based, so it should not be read as “cycles lost”. `BACLEARS` indicates resteers caused by front-end branch machinery, but not the downstream cost by itself.
- Study notes: `MS_DECODED.MS_ENTRY` is a good indicator that complex instructions are entering microcode flow; correlate it with `UOPS_RETIRED.MS` in `pipeline.json`.
