# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stress_05.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stress_05.sh`
Purpose: stress user-recovery behavior by forcibly `kill -9`ing the daemon, then removing the device with recovery enabled. Important symbols: local override of `run_io_and_remove()` using `fio --runtime=40 --time_based`, `_get_ublk_daemon_pid`, `__remove_ublk_dev_return`, and test matrix over `-g`, `-r 1`, `-i "$reissue"`, plus zero-copy/auto-zc branches. Integration role: targeted recovery regression test instead of generic stress. Risks/study notes: the final `PER_IO_DAEMON` block reuses `$reissue` after the loops, so its value depends on shell scope and last iteration; that is brittle.
