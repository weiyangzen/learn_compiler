# Research: sources/bpf-next/tools/testing/selftests/ublk/test_part_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_part_02.sh`
Purpose: regression test ensuring async partition scanning does not hang device teardown, both with and without recovery support. Important symbols: `fault_inject` target with `--delay_us 60000000`, `_add_ublk_dev_no_settle`, `_ublk_sleep`, and expected states `DEAD` or `QUIESCED` after daemon kill. Integration role: targets a partition-scan/teardown interaction, not ordinary I/O correctness. Risk: timing-based sequencing is deliberate and may be environment-sensitive.
