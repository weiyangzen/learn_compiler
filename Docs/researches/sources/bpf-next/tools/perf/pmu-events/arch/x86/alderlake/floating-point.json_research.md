# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/floating-point.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/floating-point.json`
- Purpose: floating-point execution/retirement catalog for Alder Lake, covering divider activity, FP assists, port/vector dispatch, and FLOP-style retired instruction accounting.
- Important symbols/configuration: notable families are `ARITH.FPDIV_*`, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Core-side retired arithmetic events are heavily width/type-specific (`SCALAR_*`, `128B_*`, `256B_*`, `VECTOR`, `4_FLOPS`).
- Dependencies: core retirement events rely on exact MXCSR operating mode as stated repeatedly in `PublicDescription` (`DAZ` and `FTZ` must be set). Atom/core divergence is substantial: atom uses `0xcd`/`0xc2` families while core uses `0xb0`/`0xc7`/`0xc1`.
- Integration role: this file supplies the raw events needed to build floating-point utilization and FLOP metrics, especially for top-down or HPC-style analysis.
- Risks: there are many aliases (`PORT_0` vs `V0`, etc.), and some counters represent instructions while descriptions translate them into operations/FLOPs, so consumers must not conflate instruction count with arithmetic work. Mixed atom/core definitions under shared conceptual names require unit-aware selection.
- Study notes: split the file into three layers: execution occupancy (`ARITH.*`), exception/assist signals (`ASSISTS.*`, `MACHINE_CLEARS.FP_ASSIST`), and retirement-volume/FLOP accounting (`FP_ARITH_INST_RETIRED.*`). The retired families are the most semantically rich and easiest to misread.
