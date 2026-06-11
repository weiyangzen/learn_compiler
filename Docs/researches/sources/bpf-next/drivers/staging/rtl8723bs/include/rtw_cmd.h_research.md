# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_cmd.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_cmd.h`
- Purpose/role: host command/event subsystem definitions. Important symbols are `struct cmd_obj`, `struct cmd_priv`, `struct evt_priv`, command/event buffer sizing, C2H header layouts, many H2C parameter structs (`joinbss_parm`, `setkey_parm`, `sitesurvey_parm`, etc.), work-item IDs, and public APIs for queueing commands and running `rtw_cmd_thread`.
- Risks/study: this is a central ABI between MLME/control logic and firmware/HAL; many structs are serialized into command buffers. `struct c2h_evt_hdr` uses bitfields inside `u8`, which is layout-sensitive, so prefer verifying actual parsing code when adjusting C2H formats.
