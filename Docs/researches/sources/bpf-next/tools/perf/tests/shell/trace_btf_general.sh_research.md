# Research: sources/bpf-next/tools/perf/tests/shell/trace_btf_general.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/trace_btf_general.sh`
General BTF augmentation tests for strings, buffers, and structs in `perf trace`. It traces `renameat*`, `write`, and `clock_nanosleep --force-btf`, with trace config forced through a temp `PERF_CONFIG` to stabilize output and hide arg names/durations/timestamps. Dependencies are kernel BTF, root, and `perf trace`. Integration role is broad coverage for richer BTF-based argument decoding beyond enums. Risk: output regexes are exact enough that format changes will fail tests.
