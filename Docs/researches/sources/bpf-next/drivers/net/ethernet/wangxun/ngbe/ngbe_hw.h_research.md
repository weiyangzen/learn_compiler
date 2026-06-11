# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.h`
- Public header for NGBE hardware helpers.
- Exposes EEPROM hostif checksum, SFP power control, and full hardware reset.
- Integration role: used by `ngbe_main.c` during probe/reset and by board-control paths.
- Study note: the narrow API suggests most hardware manipulation lives in shared libwx.
