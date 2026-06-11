# Research: sources/bpf-next/tools/testing/selftests/futex/functional/run.sh

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/run.sh`
Purpose: serial shell runner for the functional futex binaries.

Important symbols/configuration: invokes each compiled test in order, with blank lines between groups.

Dependencies: the compiled binaries in the same directory.

Integration role: convenience wrapper used by higher-level `futex/run.sh`.

Risks: omits some generated binaries from the Makefile (`futex_numa`, `robust_list` are not run here in the visible script), so build coverage and run coverage differ.

Study notes: useful for spotting which tests are considered part of the default functional run.
