# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_hw.c`
- NGBE hardware-reset and EEPROM-check helpers.
- Key routines: `ngbe_eeprom_chksum_hostif` uses host interface firmware command `NGBE_FW_EEPROM_CHECKSUM_CMD`; `ngbe_reset_hw` stops adapter, issues LAN reset for non-MDI MACs, resets misc/GPIO power, clears counters, reloads MAC addresses and RAR state.
- Depends on common host-interface and reset helpers in `wx_hw.h`/`libwx`, plus NGBE-specific register IDs from `ngbe_type.h`.
- Risks/study notes: `ngbe_reset_misc` toggles SFP module power through GPIO when `gpio_ctrl` is set, so reset has board-specific side effects. EEPROM validation is delegated to firmware response rather than local checksum computation.
