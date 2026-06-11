# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_common.h

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_common.h`
- Purpose: shared interface/ABI header for 8852B-class common code.
- Important symbols/configuration: packed efuse layouts `struct rtw8852bx_efuse` and nested USB/PCI variants; PMAC/TSSI helper structs `rtw8852bx_bb_pmac_info` and `rtw8852bx_bb_tssi_bak`; vtable `struct rtw8852bx_info`; inline wrappers such as `rtw8852bx_set_channel_bb()`, `rtw8852bx_set_txpwr()`, and `rtw8852bx_btc_init_cfg()`.
- Dependencies: `core.h`.
- Integration role: defines the contract between chip-specific code and the shared implementation in `rtw8852b_common.c`. The inline wrappers hide the global singleton `rtw8852bx_info` from callers.
- Risks: `__packed` efuse structs and bitfields are layout-sensitive and tightly coupled to hardware map offsets. Any reordering or type-width mistake would corrupt calibration/identity parsing. The singleton-function-table design also means all callers share one implementation instance.
- Study notes: treat this as the authoritative map for shared 8852B/8852BT data structures; offsets inside `struct rtw8852bx_efuse` are especially worth checking against parser code.
