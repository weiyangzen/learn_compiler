# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_rename.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_rename.sh`
- Purpose: quick comparative runner for the rename trigger benchmarks across six attachment modes.
- Important symbols: loop over `base kprobe kretprobe rawtp fentry fexit`, `sudo ./bench -w2 -d5 -a rename-$i`, and tail/cut-based summary extraction.
- Dependencies/integration: assumes benchmark output format where the last line contains the desired summary before a `(` separator.
- Risks/study notes: formatting is intentionally crude and depends on exact spacing/field layout in the bench output.
