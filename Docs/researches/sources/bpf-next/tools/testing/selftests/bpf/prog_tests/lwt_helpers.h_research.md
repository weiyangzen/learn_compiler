# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_helpers.h

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_helpers.h`
- Purpose: shared helpers for LWT selftests, mainly namespace setup and packet waiting/filtering.
- Important symbols/config: `RUN_TEST(name)` wrapper creates/deletes `NETNS` and runs `test_<name>()`; `__expect_icmp_ipv4()` validates ICMP echo payload shape; `wait_for_packet()` uses `select()` + `read()` with retry logic and a caller-supplied `filter_t`.
- Dependencies/integration: depends on `NETNS` macro supplied by including tests, `open_netns()/close_netns()` from `test_progs.h`, and Linux networking headers.
- Risks/study notes: `select()` mutates timeout so the helper copies it each loop; packet filters are intentionally minimal and only suitable for the specific ICMP payload-driven tests.
