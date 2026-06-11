# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/branch.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereone/branch.json`
Minimal architectural branch event catalog for AmpereOne, exposing only `ArchStdEvent` aliases like `BR_IMMED_SPEC`, `BR_RETURN_SPEC`, `BR_INDIRECT_SPEC`, `BR_MIS_PRED`, and `BR_PRED`. It depends on perf’s ARM architectural-event mapping rather than vendor encodings; study note: any finer branch analysis must come from metrics or implementation-defined files, not this file.
