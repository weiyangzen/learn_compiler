# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.h

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.h`
- Purpose: primary DSAF data model and public helper header.
- Important symbols/config: defines `struct dsaf_device`, `struct hnae_vf_cb`, TCAM key/data structs, DSAF mode enums, stats structs, and inline helpers like `hns_dsaf_tbl_tcam_addr_cfg()` and `hns_ae_get_vf_cb()`.
- Dependencies/integration: bridges the HNAE framework with DSAF-specific MAC/PPE/TCAM logic; many other files depend on these types.
- Risks/study notes: constants here are hardware-contract material, especially mode enums, mask sizes, and TCAM key bitfields. `struct hnae_vf_cb` requires `ae_handle` to stay last for `container_of()` assumptions. Good file to study first for ownership boundaries and terminology.
