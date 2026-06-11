# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/frontend.json

Source group: `group-004533-63beb151277e`
Grouped report: `Docs/researches/groups/group-004533-63beb151277e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/frontend.json`
Small frontend/decode event table focused on instruction decoding rather than retirement. Important symbols are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`, all on programmable counters `0-3` with simple `EventCode`/`UMask` pairs. Its integration role is to provide low-overhead decoder-side visibility that complements the larger pipeline stall file. Risk is interpretive: these are narrow decode signals, so they do not directly indicate throughput or retire efficiency without pairing with pipeline/uop events.
