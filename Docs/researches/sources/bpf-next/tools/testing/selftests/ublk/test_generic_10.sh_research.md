# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_10.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_10.sh`
Purpose: validates runtime size updates through the `update_size` CLI. Important symbols: `_have_feature "UPDATE_SIZE"`, `_get_disk_size`, `${UBLK_PROG} update_size -n ... -s ...`, and post-update size re-read. Integration role: covers the control path `UBLK_U_CMD_UPDATE_SIZE`. Risk: only checks observable capacity, not in-flight I/O behavior around resizing.
