# Research: sources/bpf-next/tools/perf/tests/shell/stat+shadow_stat.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+shadow_stat.sh`
Validates metric computation for `insn_per_cycle` in aggregated and per-CPU modes. It skips when system-wide mode is forbidden or hybrid PMUs are detected, runs `perf stat -M insn_per_cycle`, parses cycles/instructions, recomputes IPC via `awk`, and tolerates small floating-point deltas under `THRESHOLD=0.015`. Dependencies are system-wide stat support and stable metric formatting. Integration role is a correctness test for “shadow stat” derived metrics. Risk: parsing assumes default textual layout and metric naming.
