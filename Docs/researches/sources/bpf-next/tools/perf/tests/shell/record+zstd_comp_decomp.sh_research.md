# Research: sources/bpf-next/tools/perf/tests/shell/record+zstd_comp_decomp.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record+zstd_comp_decomp.sh`
Tests zstd-compressed perf.data recording, header reporting, decompression by `perf inject`, and semantic equivalence of report output before and after decompression. Key helpers are `skip_if_no_z_record`, `collect_z_record`, `check_compressed_stats`, and `check_compressed_output`; comparison truncates trailing summary lines with `head -n -3`. Dependencies are compression-capable `perf record`, `perf inject`, `perf report`, and `diff`. Integration role is ABI/tooling coverage for compressed perf.data handling. Risk: `rm -f "$trace_file*"` quotes the glob, so collateral files may persist.
