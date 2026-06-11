# Research: sources/bpf-next/tools/testing/selftests/net/rtnetlink_notification.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rtnetlink_notification.sh`
- Purpose: validates rtnetlink multicast and anycast address notification streams by running `ip monitor` and counting emitted events when a dummy device is created/configured/deleted.
- Important symbols/configuration: `ALL_TESTS` limits scope to `kci_test_mcast_addr_notification` and `kci_test_anycast_addr_notification`; each test uses `mktemp`, background monitor PIDs, `defer`, `kill_process`, `log_test`, and compares grep match counts against fixed expectations.
- Dependencies/integration: sources `lib.sh`; needs root and `ip`; integrates with the kselftest shell harness through `tests_run`, `RET`, `EXIT_STATUS`, `ksft_skip`, `ksft_fail`.
- Risks/study notes: assertions are timing-dependent (`sleep 1`) and output-format dependent on `ip monitor`; failure modes include older iproute2 lacking subcommands and racey monitor startup/shutdown.
