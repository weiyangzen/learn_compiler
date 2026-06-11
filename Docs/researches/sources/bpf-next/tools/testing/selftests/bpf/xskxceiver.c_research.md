# Research: sources/bpf-next/tools/testing/selftests/bpf/xskxceiver.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xskxceiver.c`
- Purpose: top-level AF_XDP selftest runner for packet-path validation across SKB, DRV, and zerocopy modes. It sets up two interfaces/sockets, selects tests, probes platform capability, and reports via `kselftest`.
- Important symbols: `ifobj_zc_avail()` probes XDP_ZEROCOPY by creating UMEM/socket state; `parse_command_line()` fills `ifobject` state and global options; `is_xdp_supported()` loads a minimal XDP program and attaches it in DRV mode as a feature probe; `run_pkt_test()` normalizes PASS/SKIP/FAIL handling.
- Dependencies: heavy reliance on helpers and data defined elsewhere: `ifobject_*`, `xsk_configure_*`, `tests`, `ci_skip_tests`, `test_init()`, `pkt_stream_*`, `worker_testapp_validate_*`, `read_procfs_val()`, `init_iface()`, and the generated skeleton `xsk_xdp_progs.skel.h`.
- Integration role: orchestrator only. It computes environment-dependent values like `umem_tailroom`, initializes both interfaces, expands plan counts for `ksft_set_plan()`, and iterates test matrix by mode and selected test id.
- Risks: lots of capability probing is side-effectful and environment-sensitive; early `exit_with_error()` paths abort the whole binary; correctness depends on kernel support, interface setup, and external helper behavior not shown here.
- Study notes: this file is the control plane. The actual packet semantics live in the test callbacks and XSK helper layer, while this code mostly handles feature gating, test scheduling, and cleanup.
