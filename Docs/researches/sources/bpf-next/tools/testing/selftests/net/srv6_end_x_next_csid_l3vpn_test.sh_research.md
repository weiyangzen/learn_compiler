# Research: sources/bpf-next/tools/testing/selftests/net/srv6_end_x_next_csid_l3vpn_test.sh

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_end_x_next_csid_l3vpn_test.sh`
- Purpose: end-to-end selftest for SRv6 `End.X` with `next-csid` flavor in an L3 VPN topology. It validates both dataplane reachability and control-plane acceptance/rejection of C-SID container layout parameters.
- Important symbols/config: `LOCALSID_TABLE_ID=90`, `VRF_TID=100`, locator constants `VPN_LOCATOR_SERVICE=fcff`, `LCBLOCK_ADDR=fcbb0000`, `LCBLOCK_BLEN=32`, `LCNODEFUNC_BLEN=16`, `DT46_FUNC=0d46`, `HEADEND_ENCAP=encap.red`. `CSID_CONTAINER_CFGS` drives valid/invalid `(lblen,nflen)` matrix tests.
- Core implementation: builds synthetic routers/hosts in netns, wires veths, installs `seg6local End.X` routes via `set_end_x_nextcsid()` / `set_end_x_ll_nextcsid()`, programs VPN policies in `__setup_l3vpn()`, and constructs compressed SID/container strings with `build_ipv6_addr()`, `build_csid()`, `build_lcnode_func_prefix()`.
- Dependencies/integration: depends on `lib.sh` for namespace lifecycle (`setup_ns`, `cleanup_all_ns`) and `ksft_skip`; uses `ip`, `ping`, `sysctl`, `grep`, `cut`, `modprobe`. Tests kernel + iproute2 support for `next-csid`, dummy devices, and VRF strict mode.
- Risks/study notes: heavy use of global mutable state and `eval`-based namespace name indirection; invalid config tests assume `ip route` fails with exit code `2`; compressed SID formatting is string-based, so locator-length changes require careful review of address builders and route rules.
