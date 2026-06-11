# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer.sh`
- Purpose: validates devlink shared-buffer occupancy reporting for physical ingress pool/TC and CPU egress pool/TC by sending a single packet and snapshotting max occupancy.
- Key symbols/config: constants `SB_POOL_ING`, `SB_POOL_EGR_CPU`, `SB_ITC_CPU_IP`, `SB_ITC_CPU_ARP`, `SB_ITC`; helpers `sb_occ_pool_check`, `sb_occ_itc_check`, `sb_occ_etc_check`; tests `port_pool_test`, `port_tc_ip_test`, `port_tc_arp_test`.
- Dependencies / study notes / risks: sources forwarding `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`; relies on `devlink sb occupancy clearmax/snapshot`, `jq`, `devlink_cell_size_get`, and explicit tc filters to ensure only one crafted packet exits the host. Snapshot semantics and CPU-port TC mapping are hardware-specific.
