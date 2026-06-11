# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stripe_04.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stripe_04.sh`
Purpose: filesystem test for stripe target in zero-copy mode. Important flags: `-t stripe -z -q 2`; then `_mkfs_mount_test`. Integration role: checks that zero-copy stripe devices remain filesystem-compatible. Risks/study notes: unlike stress tests, this script does not gate on `_have_feature "ZERO_COPY"`, so skip/failure behavior depends on `_add_ublk_dev` and helper policy.
