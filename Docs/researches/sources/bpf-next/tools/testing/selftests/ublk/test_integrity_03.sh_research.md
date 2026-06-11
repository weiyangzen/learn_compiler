# Research: sources/bpf-next/tools/testing/selftests/ublk/test_integrity_03.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_03.sh`
Purpose: similar end-to-end integrity test, but for automatic integrity handling with NVMe-style CRC metadata and plain libaio fio access. Important symbols: `--metadata_size 64 --pi_offset 48 --csum_type nvme`, corruption helpers, and the generic expected error string `Invalid or incomplete multibyte or wide character: read offset=0`. Integration role: covers a different checksum/PI format path than `test_integrity_02.sh`. Risk: the expected fio stderr text is especially brittle and indirect.
