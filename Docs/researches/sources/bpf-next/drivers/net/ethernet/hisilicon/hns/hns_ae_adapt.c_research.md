# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_ae_adapt.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_ae_adapt.c`
- Purpose: adapts DSAF/PPE/RCB/MAC blocks to the generic HNAE interface by filling `struct hnae_ae_ops`.
- Important symbols/config: `hns_ae_get_handle()` allocates `struct hnae_vf_cb` with embedded `hnae_handle`; `hns_dsaf_ops` is the concrete AE ops table; `hns_dsaf_ae_init()` switches IRQ control callbacks based on `dsaf_ver`.
- Dependencies/integration: sits directly between `hnae.c` and lower DSAF subsystems, calling into `hns_dsaf_*`, `hns_mac_*`, `hns_ppe_*`, and `hns_rcb_*`.
- Risks/study notes: VF/ring-pair allocation walks `used_by_vf` linearly with no visible locking here. Behavior is heavily split by `AE_VERSION_1` vs `AE_VERSION_2` and by `HNAE_PORT_SERVICE` vs debug port. Link adjustment on v2 drains traffic before reprogramming MAC state.
