# Research: sources/bpf-next/tools/testing/selftests/futex/run.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/run.sh`
Purpose: top-level futex test runner that enables optional color and delegates to `functional/run.sh`.

Important symbols/configuration: probes `tput` color support, exports `USE_COLOR`, then runs `(cd functional; ./run.sh)`.

Dependencies: shell, `tput`, functional subdir runner.

Integration role: umbrella entry point for the visible futex subset.

Risks: no aggregation beyond what subtests print; future subdirs would need manual addition unless hidden elsewhere.

Study notes: intentionally thin wrapper.
