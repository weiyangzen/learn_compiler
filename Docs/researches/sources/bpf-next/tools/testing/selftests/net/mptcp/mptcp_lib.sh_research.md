# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_lib.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_lib.sh`
- Purpose: shared shell support library for the MPTCP selftests, covering result formatting, TAP reporting, feature gating, namespace setup, counter collection, PM command abstraction, and event capture.
- Important symbols/config: exported KSFT codes, event IDs (`MPTCP_LIB_EVENT_*`), address family constants, TAP/subtest state (`MPTCP_LIB_SUBTESTS`, `MPTCP_LIB_TEST_COUNTER`), color configuration, and the `MPTCP_LIB_IP_MPTCP` switch choosing `ip mptcp` vs `pm_nl_ctl`.
- Key mechanics: `mptcp_lib_result_*()` builds TAP lines with elapsed time; `mptcp_lib_check_*()` gates on files/tools/kallsyms/kernel version; `mptcp_lib_nstat_*()` snapshots TCP/MPTCP counters; `mptcp_lib_pm_nl_*()` normalizes endpoint/limit operations across the two backends; `mptcp_lib_events()` spawns `./pm_nl_ctl events`.
- Dependencies: `../lib.sh` for namespace helpers and `wait_local_port_listen`, plus standard Linux tools (`ip`, `ss`, `nstat`, `ps`, `kill`, `dd`) and procfs/sysctls.
- Integration role: foundational glue for all shell-based MPTCP tests in this subset; it centralizes output semantics and backend differences so test scripts can stay scenario-focused.
- Risks: many helpers exit the whole test on missing prerequisites; `/tmp/${ns}.*` is a shared naming scheme; string parsing of `ss`, `nstat`, and event logs is format-sensitive.
- Study notes: the most important abstractions are `mptcp_lib_pm_nl_*`, `mptcp_lib_get_counter()`, `mptcp_lib_result_print_all_tap()`, and `mptcp_lib_verify_listener_events()`; understanding the `ip mptcp`/`pm_nl_ctl` dual path explains most conditional formatting code.
