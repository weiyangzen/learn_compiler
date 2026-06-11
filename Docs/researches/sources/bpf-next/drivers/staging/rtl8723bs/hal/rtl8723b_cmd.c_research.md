# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_cmd.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_cmd.c`
Firmware-command and reserved-page implementation. It serializes H2C messages through four hardware message boxes, constructs beacon/PS-Poll/null/QoS-null frames for firmware reserved pages, sends media-status/RSSI/MACID/power-mode commands, programs LPS parameters, and updates firmware rate masks. Key symbols are `FillH2CCmd8723B`, `rtl8723b_set_FwRsvdPage_cmd`, `rtl8723b_set_FwMediaStatusRpt_cmd`, `rtl8723b_set_FwMacIdConfig_cmd`, `rtl8723b_set_FwPwrMode_cmd`, `rtl8723b_download_rsvd_page`, and `rtl8723b_Add_RateATid`. Dependencies: many register macros, H2C field macros from `hal_com_h2c.h`, xmit-frame allocation/coalescing helpers, beacon/MLME state, and ODM rate-bitmap logic. Integration role: main firmware control plane for association, power-save, coexistence, and rate adaptation. Risks/study notes: reserved-page download is retry-heavy and timing-sensitive; H2C max payload is only 7 bytes; several code paths manipulate beacon-control bits and firmware TXQ state directly.
