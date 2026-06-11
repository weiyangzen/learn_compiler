# Research: sources/bpf-next/tools/testing/selftests/damon/_common.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/_common.sh`
Purpose: minimal shared shell dependency gate for DAMON shell tests. Important symbols: `check_dependencies()` enforces root or exits with `ksft_skip`. Dependencies: caller-defined `ksft_skip`. Integration role: common preamble for shell scripts that manipulate DAMON sysfs/module parameters. Risks: assumes `ksft_skip` is set by the caller before sourcing/use. Study notes: intentionally tiny; all DAMON shell tests layer their own specific environment checks on top.
