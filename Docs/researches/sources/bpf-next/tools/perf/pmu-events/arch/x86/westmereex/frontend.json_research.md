# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/frontend.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/frontend.json`
- Purpose: small front-end decode catalog focused on macro-instruction decoding behavior.
- Important symbols/config: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`, all programmable on counters `0-3`.
- Dependencies/integration role: complements the broader pipeline file with a narrow decode-oriented view. These events help analyze front-end efficiency and instruction fusion rates.
- Risks: the file is intentionally sparse, so anyone studying front-end bottlenecks must combine it with `pipeline.json` events like `ILD_STALL.*`, `INST_DECODED.DEC0`, and `UOPS_DECODED.*`.
- Study notes: the main value here is the contrast between raw decode volume and fusion behavior; it is a good starting point for fusion-sensitive workloads.
