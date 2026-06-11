# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_mdb.sh

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_mdb.sh`
Purpose: large VXLAN MDB selftest covering control-plane UAPI and data-plane forwarding for IPv4/IPv6 underlays and overlays.

Important symbols/config:
- `CONTROL_PATH_TESTS`, `DATA_PATH_TESTS`, `TESTS` partition the suite.
- `setup_common_ns()` builds the reusable topology: `br0`, VLAN SVIs `br0.10/.20/.4000`, external `vx0` with `vnifilter`, VLAN-to-VNI mapping `10->10010`, `20->10020`, `4000->14000`, and bridge `vlan_tunnel on`.
- `log_test()`, `run_cmd()`, `tc_check_packets()` are the local assertion/execution primitives.

Dependencies:
- `lib.sh` for namespace helpers and `ksft_skip`.
- Runtime tools: `ip`, `bridge`, `tc`, `jq`, `mausezahn`.

Integration role:
- `basic_common()`, `star_g_common()`, `sg_common()`, `dump_common()`, `flush()` exercise `bridge mdb` add/replace/get/del/flush behavior and error handling.
- Data-path helpers use `tc flower` counters plus `mausezahn` traffic to validate encapsulation parameters, `(*,G)` include/exclude behavior, P2MP delivery, egress VNI translation, all-zeros catchall MDB entries, MDB/FDB interaction, and a long-running churn test (`mdb_torture_common()`).

Risks:
- Heavy timing dependence: `sleep 5` after setup and `sleep 0.1` before reading `tc` stats.
- `run_cmd()` uses `eval`, so correctness depends on carefully composed command strings.
- Many checks assume exact `bridge` exit codes (`254`, `255`).
- Visible typo in `star_g_common()`: `bridge ... get dev vx0 grep grp ...` likely breaks one lookup case.

Study notes:
- Good reference for VXLAN MDB semantics around `src_vni`, optional `vni`/`dst_port`/`via`, implicit `(S,G)` entries from `(*,G)` source lists, and catchall `grp 0.0.0.0` / `grp ::`.
- `dump_common()` is a scale test of dump marker correctness, not just functionality.
