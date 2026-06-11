# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_HWConfig.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_HWConfig.h`
Declares the RX PHY-status report structure for 11n, the config-loader entry points, and `odm_signal_scale_mapping()`. Important symbol is `struct phy_status_rpt_8192cd_t`, which describes the packed hardware report layout used by `odm_HWConfig.c`. Integration role: ABI-facing definition between RX descriptor parsing and ODM logic. Study note: bitfield layout depends on `ODM_ENDIAN_TYPE`.
