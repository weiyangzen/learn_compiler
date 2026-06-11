# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/sw.c

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/sw.c`
- Purpose: software/HAL bring-up for the PCI driver: default power-management knobs, firmware allocation/request, interrupt masks, HAL op table, PCI IDs, and module parameters.
- Important symbols: `rtl88e_init_sw_vars`, `rtl88e_deinit_sw_vars`, `rtl8188ee_hal_ops`, `rtl88ee_mod_params`, `rtl88ee_hal_cfg`, and `rtl88ee_pci_ids`.
- Dependencies/integration: binds the 8188EE-specific callbacks into generic `rtlwifi` PCI/core infrastructure; maps abstract HAL register IDs to `reg.h` constants; requests `rtlwifi/rtl8188efw.bin`.
- Risks/study notes: several behaviors are hard-coded here, especially ASPM defaults and IRQ masks. `get_btc_status()` always returns `false`, so BT coexist status is effectively stubbed. The module-parameter description says `fwlps` default is `1`, but `rtl88ee_mod_params.fwctrl_lps` is initialized to `false`, which is a visible documentation/config drift.
