# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_17.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_17.sh`
Purpose: regression test for cleanup after a recovery attempt that dies mid-fetch. Important symbols: initial `_add_ublk_dev -t fault_inject -r 1`, `__ublk_kill_daemon ... QUIESCED`, recovery with `--die_during_fetch 1`, and expected exit code `137`. Integration role: targets a hard teardown corner case in recovery state machines. Risk: success is partly defined by non-hanging delete behavior rather than a precise internal state check.
