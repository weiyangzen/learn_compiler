# Research: sources/bpf-next/tools/testing/selftests/ublk/test_integrity_01.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_01.sh`
Purpose: checks that integrity metadata configuration is surfaced correctly through block-layer capability ioctls and sysfs. Important symbols: helper `_check_value`, device setups with `--metadata_size`, `--integrity_capable`, `--integrity_reftag`, `--csum_type`, `--tag_size`, and comparisons against `/sys/block/.../integrity/*`. Integration role: validates `ublk_set_integrity_params()` and related null-target parameter plumbing. Study note: mostly a configuration ABI test, not an I/O correctness test.
