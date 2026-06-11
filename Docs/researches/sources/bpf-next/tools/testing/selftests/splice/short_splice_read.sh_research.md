# Research: sources/bpf-next/tools/testing/selftests/splice/short_splice_read.sh

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/splice/short_splice_read.sh`
Purpose: broader shell test matrix for splice behavior on procfs and sysfs pseudo-files, especially short reads and unsupported splice paths. Important symbols: `expect_success`, `expect_failure`, `do_splice`, `test_splice`, and target files under `/proc`, `/proc/sys`, and `/sys/module/test_module`. Dependencies/integration: uses `splice_read` helper, `cat`, `grep`, `cut`, and `modprobe test_module`. Risks: expectations intentionally mix success and failure because splice fallback was removed; comments explain historical context. Study notes: it compares splice output to ordinary `cat` output and treats unsupported splice as a successful negative test.
