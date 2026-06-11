# Research: sources/bpf-next/tools/perf/tests/shell/lock_contention.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lock_contention.sh`
Large end-to-end test suite for `perf lock record` and `perf lock contention`, including BPF-backed mode. Important functions cover recording, concurrent pipe mode, aggregation variants (`-t`, `-l`, `--lock-cgroup`), filters (`-Y`, `-L`, `-S`, `-G`), and CSV output structure; `check()` enforces root, tracepoint presence, and minimum CPU count. Dependencies include lock contention tracepoints, optional BPF support, `perf bench sched messaging`, and stderr-based result parsing. It integrates as CLI-level functional coverage for both perf.data replay and live BPF collection paths. Risks/study notes: assertions are mostly line-count and grep based, so output-format drift can break tests; many branches silently skip features when BPF is unavailable.
