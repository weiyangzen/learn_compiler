# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/vxlan.sh`
- Purpose: mlxsw-specific VXLAN selftest covering configuration sanitization and “offload” indication for FDB entries, local decap routes, and VLAN-aware bridge setups.
- Important symbols/config: env-tunable addresses (`LOCAL_IP_1/2`, `PREFIX_LEN`, `MC_IP`, `IP_FLAG`), `UDPCSUM_FLAFS` string passed into `ip link add`, `ALL_TESTS`, `TIMEOUT`; shared helpers come from `../../../net/forwarding/lib.sh`.
- Integration role: creates bridges, VXLAN devices, dummy devices, and bridge/FDB/VLAN state, then validates kernel/user visible offload markers via `bridge fdb show` and `ip route show table local`.
- Dependencies: `ip`, `bridge`, selftest lib functions like `check_err`, `check_fail`, `busywait`, `wait_for_offload`, `grep_bridge_fdb`, `log_test`.
- Risks: highly timing-sensitive; assumes offload indication semantics in `bridge`/`ip` output; cleanup correctness matters because many tests mutate shared names (`br0`, `vxlan0`, `vxlan1`); typoed variable name `UDPCSUM_FLAFS` is intentional locally but easy to misread.
- Study notes: the script models mlxsw constraints explicitly: single-VTEP shared properties, multicast/TTL/TOS/local-IP restrictions, and VLAN/VNI mapping rules.
