# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/floating-point.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/floating-point.json`
- Purpose: Tiger Lake floating-point arithmetic and FP-assist event table, mostly for retired scalar/vector FLOP classification by width and precision.
- Important symbols/config: Main families are `ASSISTS.FP` and `FP_ARITH_INST_RETIRED.*`; widths are split into scalar, `128B`, `256B`, `512B`, plus grouped aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`. Most events can run on all eight generic counters.
- Dependencies/integration: Depends on perf JSON schema and on hardware interpretation of `UMask` subsets of `0xc7`; integrates with metric groups such as `Flops`, `FpScalar`, and `FpVector` named in `metricgroups.json`.
- Risks/study notes: Descriptions explicitly warn that some instructions count twice and that DAZ/FTZ in `MXCSR` must be set for intended semantics. These are not raw FLOP totals unless the consumer understands per-event operation multiplicity.
