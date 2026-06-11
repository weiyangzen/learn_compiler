# Research: sources/bpf-next/tools/testing/selftests/ntb/ntb_test.sh

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/ntb/ntb_test.sh`
Purpose: orchestrates debugfs-based NTB endpoint validation for local or two-host setups, covering ports, links, doorbells, scratchpads, messages, memory windows, ping-pong, MSI, and performance. Important symbols/configuration: `REMOTE_HOST`, `DEBUGFS`, `PERF_RUN_ORDER`, `MAX_MW_SIZE`, `MW_SIZE`, helpers for remote file access (`split_remote`, `read_file`, `write_file`, `check_file`), module lifecycle via `_modprobe`, and major phases `ntb_tool_tests`, `ntb_pingpong_tests`, `ntb_msi_tests`, `ntb_perf_tests`. Dependencies/integration: assumes root, ssh for remote execution, NTB debugfs layouts, and kernel modules `ntb_tool`, `ntb_pingpong`, `ntb_msi_test`, `ntb_perf`, `ntb_transport`; many checks compare debugfs state across peers. Risks/study notes: heavy reliance on shell quoting and remote `echo > file` semantics, some temp-file cleanup logic in `mw_check()` is brittle, and failures usually `exit -1` immediately, so the script is more of an integration harness than a diagnostically rich test runner.
