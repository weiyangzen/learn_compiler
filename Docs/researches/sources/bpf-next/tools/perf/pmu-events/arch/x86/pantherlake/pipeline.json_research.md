# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/pipeline.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/pipeline.json`
- Purpose: large declarative PMU event catalog for Panther Lake core and atom pipeline behavior. It mixes architectural events, microarchitectural pipeline/stall signals, branch/retire counters, TMA/topdown slots, divider usage, execution-port utilization, and recovery/clear events.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `Deprecated`, `MSRIndex`/`MSRValue`, `SampleAfterValue`, and `Unit`. `Unit` splits semantics between `cpu_core` and `cpu_atom`; several names exist twice with different encodings/descriptions by unit.
- Notable symbol families: `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `EXE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `LD_BLOCKS.*`, `TOPDOWN.*`, `TOPDOWN_*`, `UOPS_*`, and `ARITH.*`. Precise/TPEBS variants are explicitly encoded as separate events rather than flags on the base event.
- Dependencies/configuration visible in file: some events require fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, `TOPDOWN.SLOTS`), some are restricted to specific programmable counters, and some require auxiliary MSR programming (`MSRIndex`/`MSRValue`) or LBR enablement (`MISC_RETIRED.LBR_INSERTS`).
- Integration role: path and schema indicate this is the main per-architecture event-definition source for perf PMU lookup on Panther Lake; tools can resolve human event names into raw encodings and metadata.
- Risks: high alias density and duplication across `cpu_core`/`cpu_atom`; deprecated names remain active aliases; identical `EventName` with different `EventCode`/`UMask` per unit can cause wrong-event selection if unit handling is loose; PEBS/TPEBS and MSR-backed events need special handling beyond raw `EventCode`.
- Study notes: read it as several subcatalogs rather than one flat file. First separate atom vs core, then architectural vs model-specific, then precise vs non-precise aliases. The `TOPDOWN.*`/`UOPS_RETIRED.SLOTS`/`TOPDOWN.SLOTS(_P)` cluster is the backbone for top-down analysis.
