# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/stall.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/stall.json`
Defines architectural stall counters plus T410-specific raw stall reasons. Core symbols are slot- and cycle-based frontend/backend stall totals (`STALL_*`, `STALL_SLOT*`) and refined reasons such as frontend memory/TLB/flow/flush and backend memory/L1D/TLB/store/busy/interlock/rename; vendor events then expose concrete rename/IQ/fullness sources like `FLAG_DISP_STALL`, `GEN_DISP_STALL`, `LS_IQ_STALL`, and `CSDB_STALL`. Dependencies are perf’s slot-based metric system and the `#slots * cpu_cycles` formulas used elsewhere, notably `sbsa.json`. Integration role is to provide the denominator inputs for topdown metrics and diagnosis of where dispatch or rename stops. Risk is that cycle counters and slot counters are not interchangeable, and `STALL`/`STALL_SLOT` are defined as sums of frontend and backend views that users may incorrectly combine again. Study note: the custom `STALL_SLOT_FRONTEND_WITHOUT_MISPRED` is useful for separating fetch starvation from branch recovery effects.
