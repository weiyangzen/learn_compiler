# Research: sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx2/otx2_cpt_devlink.c`
- Purpose: devlink integration for OcteonTX2 CPT PF, exposing engine-group management knobs and firmware version reporting.
- Important symbols: devlink params `egrp_create`, `egrp_delete`, `t106_mode`; `otx2_cpt_devlink_info_get`; `otx2_cpt_register_dl` and `otx2_cpt_unregister_dl`.
- Dependencies: devlink core plus PF engine-group helpers and AF register read/write helpers.
- Integration role: provides a supported management-plane interface instead of sysfs-only control, including firmware version visibility per engine type.
- Risks: `t106_mode` changes are blocked only when VFs or engine groups exist; correctness depends on external helpers `otx2_cpt_dl_custom_egrp_*()` not shown here.
- Study notes: firmware version reporting walks engine groups and publishes `fw.ae`, `fw.se`, and `fw.ie` if present.
