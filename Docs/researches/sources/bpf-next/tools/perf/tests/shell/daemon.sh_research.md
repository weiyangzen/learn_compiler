# Research: sources/bpf-next/tools/perf/tests/shell/daemon.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/daemon.sh`
- Purpose: integration tests for `perf daemon` session management.
- Important symbols/config: helpers parse colon-separated `perf daemon -x:` output; `daemon_start()` waits for `perf daemon ping`; tests cover listing sessions, live config reload, stop semantics, switch-output signaling, ping health, and lock-file exclusion.
- Dependencies/integration: uses temp config files, temp base dirs, `perf daemon start/stop/ping/signal`, and shell polling loops.
- Risks/study notes: race-sensitive. The repeated polling and `tail --pid` usage show the expected process-control contract.
