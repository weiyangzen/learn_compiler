# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_join.sh

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_join.sh`
- Purpose: main MPTCP path-manager/selftest orchestrator; it creates namespaces, configures endpoints/filters, runs transfers, and validates a very large matrix of JOIN, ADD_ADDR, RM_ADDR, fallback, backup, fullmesh, userspace-PM, checksum, and error-path behaviors.
- Important symbols/config: global temp files and namespace state (`ns1`, `ns2`, `evts_ns*`), protocol tools (`iptables`, `ip6tables`), timeouts, and many per-test knobs (`addr_nr_ns*`, `test_linkfail`, `speed`, `sflags`, `fullmesh`, `fastclose`, checksum/failure counters). `all_tests_sorted` defines the CLI-addressable subtest groups and execution order.
- Key mechanics: `reset*()` variants rebuild per-test state and optionally enable cookies/events/checksum/failure rules; `do_transfer()` launches `./mptcp_connect` in both namespaces, applies dynamic PM endpoint changes via `pm_nl_*`, waits for completion, captures `nstat`, and validates file transfers; the numerous `chk_*` helpers compare kernel counters and `ss` output against expected MPTCP state.
- Dependencies: heavily relies on `mptcp_lib.sh`, `./mptcp_connect`, `./pm_nl_ctl`, `ip`, `tc`, `ss`, `nstat`, `iptables`/`ip6tables`, `tcpdump`, and kernel MPTCP counters/symbols/sysctls.
- Integration role: this is the highest-level scenario driver for selftests in this directory; it consumes the shared shell library abstractions and exercises both kernel PM and userspace PM APIs.
- Risks: very stateful global-variable design, extensive timing/sleep heuristics, environment-sensitive counter expectations, and shell pipelines/subshells make failures hard to localize; many tests gate on `/proc/kallsyms` symbol names, so backports/renames can change behavior.
- Study notes: useful entry points are `reset()`, `run_tests()`, `do_transfer()`, `pm_nl_set_endpoint()`, then the `chk_*` validators; the script tolerates some retransmission-induced overcounts and marks some scenarios flaky rather than strictly failing.
