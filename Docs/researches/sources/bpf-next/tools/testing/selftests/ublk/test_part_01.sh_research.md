# Research: sources/bpf-next/tools/testing/selftests/ublk/test_part_01.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_part_01.sh`
Purpose: verifies automatic partition scanning and the `--no_auto_part_scan` feature, including manual reread via `blockdev --rereadpt`. Important symbols: `format_backing_file()` using a temporary loop-backed ublk device plus `sfdisk`, `test_auto_part_scan()`, and `test_no_auto_part_scan()`. Integration role: checks CLI flag plumbing and visible `/dev/ublkbXpY` partition node behavior. Risks/study notes: depends on udev settling and external partitioning tools.
