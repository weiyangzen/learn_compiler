# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/pipeline.json

Source group: `group-004530-27de44c772ca`
Grouped report: `Docs/researches/groups/group-004530-27de44c772ca_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/snowridgex/pipeline.json`
Purpose: Snow Ridge X PMU definitions for control-flow retirement, speculation recovery, front-end/back-end topdown slots, clocks, retired instructions/uops, load blocking, and machine clears.

Important symbols/configuration:
- Branch retirement and misprediction families use `EventCode: 0xc4` and `0xc5`, with fine-grained `UMask` selectors such as `JCC`, `TAKEN_JCC`, `RETURN`, `IND_CALL`, and `NON_RETURN_IND`; many are `PEBS: 1`.
- Clock and retired-instruction events include both fixed-counter names (`CPU_CLK_UNHALTED.CORE`, `.REF_TSC`, `INST_RETIRED.ANY`) and programmable-counter aliases (`*_P` forms).
- `LD_BLOCKS.*` on `EventCode: 0x03` separates `4K_ALIAS`, `DATA_UNKNOWN`, `STORE_FORWARD`, and aggregate `ALL`; all are `PEBS: 1`.
- `MACHINE_CLEARS.*` on `EventCode: 0xc3` covers aggregate, disambiguation, page-fault, and self-modifying-code causes.
- Topdown slot-accounting is encoded via `TOPDOWN_BAD_SPECULATION` (`0x73`), `TOPDOWN_BE_BOUND` (`0x74`), `TOPDOWN_FE_BOUND` (`0x71`), and `TOPDOWN_RETIRING.ALL` (`0xc2`).
- Uop/instruction retirement uses `INST_RETIRED.ANY(_P)`, `UOPS_ISSUED.ANY`, and `UOPS_RETIRED.*`; some `UOPS_RETIRED` subevents share `EventCode: 0xc2` with `TOPDOWN_RETIRING.ALL`, differentiated by `UMask`.

Dependencies:
- Depends on perf’s event-description loader understanding fixed-counter versus programmable-counter entries.
- Precise events depend on `PEBS` support.
- The topdown family depends on consumer logic knowing these are slot metrics rather than literal instruction or cycle counts.

Integration role:
- Provides the core execution-pipeline and topdown-analysis vocabulary for Snow Ridge X in `tools/perf`, enabling both low-level raw event use and higher-level performance diagnosis.

Risks:
- Same hardware event code may back very different semantics; for example `0xc2` is used for retiring slots and several uop-retirement subevents, so tooling must respect `EventName`/`UMask` pairings exactly.
- Deprecated entries like `CYCLES_DIV_BUSY.ANY`, `TOPDOWN_BAD_SPECULATION.MONUKE`, and `TOPDOWN_BE_BOUND.STORE_BUFFER` remain present and can confuse metric selection.
- Fixed-counter and programmable aliases expose the same conceptual metric through different hardware paths; double-counting is possible if both are used together without care.
- Topdown events count “issue slots” or “retirement slots,” not instructions, so naive ratio calculations against ordinary counters may be wrong.

Study notes:
- This file encodes a practical hierarchy for execution diagnosis: clocks/instructions for baseline, branch retire/mispredict for control flow, `LD_BLOCKS` and `MACHINE_CLEARS` for replay-like disruptions, then topdown events for slot attribution.
- `PublicDescription` text is most informative for `TOPDOWN_*` entries; it clarifies which recovery windows or frontend/backend causes are included, which matters more than the short `BriefDescription`.
