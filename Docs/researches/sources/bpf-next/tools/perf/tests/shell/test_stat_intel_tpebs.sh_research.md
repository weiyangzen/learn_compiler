# Research: sources/bpf-next/tools/perf/tests/shell/test_stat_intel_tpebs.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_stat_intel_tpebs.sh`
Intel-only exclusive test for stat counting with `--record-tpebs`. It skips non-Intel or paranoid contexts, probes `cache-misses:p` recording support, runs `perf stat -e cache-misses:R --record-tpebs -a sleep 0.01`, and checks the combined output includes `perf record` messages and the event name. Dependencies are Intel PMU support for the chosen event and TPEBS record integration. Integration role is CLI-level validation that stat can trigger background recording in TPEBS mode. Risk: output-format based, not count-based.
