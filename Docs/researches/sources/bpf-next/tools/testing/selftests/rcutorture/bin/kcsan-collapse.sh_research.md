# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kcsan-collapse.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kcsan-collapse.sh`
- Purpose: summarizes KCSAN bug lines across all `console.log` files in a results tree.
- Important symbols: gated by `TORTURE_KCONFIG_KCSAN_ARG`; extracts `BUG: KCSAN:` lines, strips timestamps, deduplicates, and writes `$resultsdir/kcsan.sum`.
- Dependencies/integration: invoked by end-of-run reporting.
- Risks/study notes: summary granularity is per exact bug line, not deeper stack grouping.
