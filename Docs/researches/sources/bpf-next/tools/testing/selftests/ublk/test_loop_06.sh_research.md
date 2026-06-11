# Research: sources/bpf-next/tools/testing/selftests/ublk/test_loop_06.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_loop_06.sh`
Purpose: loop-target write/verify test in user-copy mode. Important symbols: `_add_ublk_dev -t loop -u`. Integration role: exercises the `ublk_user_copy()` path in `kublk.c`. Risk: data copying is chunked in userspace, so this test is the main direct validation of that logic.
