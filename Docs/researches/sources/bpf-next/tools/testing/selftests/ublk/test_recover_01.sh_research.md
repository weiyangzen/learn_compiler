# Research: sources/bpf-next/tools/testing/selftests/ublk/test_recover_01.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_01.sh`
Purpose: broad recovery test matrix for null, loop, and stripe targets in normal copy mode, including regular, batch, and reissue recovery variants. Important symbols: `ublk_run_recover_test()`, `run_io_and_recover 256M "kill_daemon"`, and the sets of backgrounded invocations with `-r 1`, `-b`, and `-i 1`. Integration role: main end-to-end validation of recovery support across targets. Study note: parallel background execution increases coverage but can complicate failure attribution.
