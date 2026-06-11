# Research: sources/bpf-next/tools/testing/selftests/ublk/metadata_size.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/metadata_size.c`
Purpose: small standalone utility to query logical block metadata capability via `FS_IOC_GETLBMD_CAP`. Important symbols: `struct logical_block_metadata_cap cap`, `ioctl(fd, FS_IOC_GETLBMD_CAP, &cap)`, and the three printed fields `lbmd_size`, `lbmd_pi_offset`, `lbmd_pi_size`. Dependencies/integration: used by shell helpers in `test_common.sh` to validate integrity-related device configuration. Risks/study notes: pure inspection tool; no kselftest wrapper around it.
