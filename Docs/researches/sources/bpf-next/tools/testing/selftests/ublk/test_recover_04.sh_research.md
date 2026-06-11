# Research: sources/bpf-next/tools/testing/selftests/ublk/test_recover_04.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_04.sh`
Purpose: recovery test matrix for user-copy mode across null, loop, and stripe targets. Important symbols: `-u` on all invocations and the same `kill_daemon` recovery helper path as other recovery scripts. Integration role: ensures the user-copy data path survives daemon restart and request replay/reissue scenarios. Risk: as with the zero-copy suite, failures can mix copy-mode and recovery bugs.
