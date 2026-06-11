# Research: sources/bpf-next/tools/testing/selftests/ublk/test_batch_01.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_batch_01.sh`
Purpose: smoke test for `UBLK_F_BATCH_IO` on both `loop` and `stripe` targets, verifying basic mkfs/mount behavior. Important symbols: `_have_feature "BATCH_IO"`, `_add_ublk_dev -t loop -q 2 -b`, and a second `stripe` device with `--auto_zc`. Dependencies/integration: relies on `test_common.sh` helpers, root privileges, and the `kublk` binary. Study note: it covers two target types to ensure batch mode integrates beyond the null path.
