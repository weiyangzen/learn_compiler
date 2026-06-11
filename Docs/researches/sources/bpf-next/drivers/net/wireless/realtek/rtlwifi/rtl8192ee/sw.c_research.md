# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/sw.c

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/sw.c`
- Purpose: software-side bring-up for the RTL8192EE PCIe device; wires the chip into `rtlwifi` via `rtl_hal_ops`, `rtl_hal_cfg`, PCI IDs, PM ops, and module parameters.
- Important symbols/configuration: `rtl92ee_init_sw_vars()` seeds RX/TX config, IRQ masks, power-save defaults, ASPM policy, band/mode (`2.4G`, single MAC/PHY), allocates `rtlhal.pfirmware`, and asynchronously requests `rtlwifi/rtl8192eefw.bin`. `rtl92ee_init_aspm_vars()` hard-codes several ASPM/D3 defaults and gates support through `mod_params->aspm_support`.
- Dependencies: heavy dependence on shared `rtlwifi` core/PCl/mac80211 glue (`rtl_priv`, `rtl_pci`, `rtl_fw_cb`, BT coexist ops, register macros from `reg.h`/`def.h`).
- Integration role: this is the main registration unit for 8192EE; other files supply the function bodies referenced by `rtl8192ee_hal_ops` and the constant tables used during PHY/RF init.
- Risks: firmware request is async, so later init paths must tolerate firmware not being ready immediately; many defaults are literal constants with chipset-specific assumptions; `rtl92ee_get_btc_status()` always returns `true`, so coexistence capability is effectively unconditional in this view.
- Study notes: the `rtl92ee_hal_cfg.maps[]` table is the cross-chip abstraction layer; understanding it explains how generic `rtlwifi` code reaches chip-specific registers and interrupt bits.
