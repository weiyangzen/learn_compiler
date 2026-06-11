# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_selftests.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_selftests.c`
- Purpose: offline ethtool self-tests focused on TSNEP gate-control/TAPRIO hardware behavior rather than datapath traffic.
- Important symbols: test enum/string table, gate-control helpers (`enable_gc_timeout`, `gc_delayed_enable`, `check_gate`), and TAPRIO scenario runners (`tsnep_test_taprio`, `tsnep_test_taprio_change`, `tsnep_test_taprio_extension`).
- Dependencies: depends on TSNEP PTP time reads, TSNEP TC programming (`tsnep_tc_setup()`), and hardware gate-control registers/GCL state stored in `adapter->gcl`.
- Integration role: `tsnep_ethtool_get_test_count/strings/self_test()` plug into ethtool self-test reporting and mark failures via `ETH_TEST_FL_FAILED`.
- Risks/study notes: tests are timing-sensitive and hardware-stateful. They deliberately spin across many timing offsets and compare live gate register state against software reconstruction of expected GCL transitions. No online tests are provided; non-offline invocation just returns zeros.
