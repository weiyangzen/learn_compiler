# Research: sources/bpf-next/tools/perf/tests/shell/stat+std_output.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+std_output.sh`
STD-output linter for default `perf stat` event/metric presentation. It sources `lib/stat_output.sh`, defines approved default event names and expected metric tags, then uses a `commachecker` that strips prefixes according to mode and validates event names/metrics in the output file. Dependencies are shared stat helper, default perf stat formatting, and topology gating. Integration role is regression coverage for default human-readable stat output. Risk: highly format- and naming-sensitive; some metric families are explicitly skipped via prefixes like `tma_` and `TopdownL1`.
