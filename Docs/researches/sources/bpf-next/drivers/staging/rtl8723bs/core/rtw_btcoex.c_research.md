# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_btcoex.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_btcoex.c`
- Purpose: thin coexistence shim between generic driver events and HAL-level Bluetooth coexistence routines.
- Key symbols: `rtw_btcoex_MediaStatusNotify()`, `rtw_btcoex_HaltNotify()`, `rtw_btcoex_RejectApAggregatedPacket()`, `rtw_btcoex_LPS_Enter()`, `rtw_btcoex_LPS_Leave()`.
- Dependencies/integration: depends on `hal_btcoex_*` APIs plus power-save and MLME internals. AP connect notification additionally triggers `HW_VAR_DL_RSVD_PAGE`.
- Risks: behavior is mostly delegated, so correctness depends on opaque HAL callbacks; power-save enter/leave directly toggles driver power state around BT coexistence policy.
- Study notes: `rtw_btcoex_RejectApAggregatedPacket()` explicitly disables ADDBA acceptance and issues `DELBA` to the current STA, showing one concrete coexistence tradeoff.
