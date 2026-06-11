# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/main.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/main.c`
- Purpose: registers the NIC app type and hooks DCB initialization/cleanup into vNIC lifecycle.
- Important symbols/configuration: `nfp_nic_init()` sanity-checks ETH table count vs. `max_data_vnics`; `nfp_nic_vnic_alloc()/free()` manage `struct nfp_app_nic_private`; `app_nic` publishes init/SR-IOV/vNIC callbacks.
- Dependencies/integration: ties NIC-specific code into the wider `nfp_app` framework; DCB support comes from `dcb.c`.
- Risks/study notes: logic is small, but the count check enforces a topology assumption between management-reported ports and data vNICs.
