# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.h`
- Public header for shared VF configuration helpers.
- Exposes MSI-X, RSS, TX, and RX ring setup helpers plus UC list synchronization.
- Integration role: used by `wx_vf_common.c` and potentially chip-specific VF startup code.
- Study note: all functions are thin hardware-setup interfaces; policy sits in `wx_vf_common.c`.
