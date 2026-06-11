# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app_nic.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_app_nic.c`
- Purpose: minimal NIC-app helpers for attaching a physical port object to a vNIC and populating its MAC address.
- Important symbols/deps: `nfp_app_nic_vnic_init_phy_port()` allocates and initializes `nn->port` from the PF ETH table; `nfp_app_nic_vnic_alloc()` uses that result and then calls `nfp_net_get_mac_addr()`.
- Integration/risk notes: depends on `nfp_port` allocation/init APIs and is used by NIC-style apps via the `nfp_app_type` table. Error handling treats “invalid port type” as a non-fatal “skip” signal, which is worth remembering when tracing vNIC enumeration.
