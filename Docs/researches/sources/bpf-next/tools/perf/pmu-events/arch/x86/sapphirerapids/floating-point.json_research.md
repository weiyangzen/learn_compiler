# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/floating-point.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/floating-point.json`
- Purpose: floating-point execution/retirement event catalog, covering divider utilization, FP assists, port dispatch, flop-width buckets, and half-precision extensions.
- Important symbols/config: `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`; several names are explicit aliases (`PORT_0`/`V0`, etc.).
- Dependencies/integration: retirement events encode semantic FLOP buckets via `UMask` and depend on MXCSR `DAZ`/`FTZ` settings per descriptions; all use programmable counters `0..7`, so they fit the core counter model from `counter.json`.
- Risks: the same instruction may count multiple operations, so these are not raw instruction counts; alias pairs can duplicate user-visible names; half-precision events in `...RETIRED2` are a separate family and easy to omit when studying AMX/AVX-512-era workloads.
- Study notes: split this file into utilization (`ARITH`, `DISPATCHED`), assist pathologies (`ASSISTS`), and arithmetic retirement buckets by scalar/vector and width; the width-specific retired events are the basis for FLOP-rate metrics.
