# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.h

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/main.h`
- Purpose: primary public header for the driver core, defining almost all shared enums, bitfields, capability tables, runtime structs, and exported core APIs.
- Important configuration/modeling:
  - Core capacity constants such as `RTW_MAX_MAC_ID_NUM`, `RTW_MAX_SEC_CAM_NUM`, `RTW_SCAN_MAX_SSIDS`, queue counts, channel widths, SAR band count, and watchdog cadence.
  - Central enums for HCI type, band/bandwidth, RF path/type, queue IDs, firmware type, regulatory domain, driver flags, power modes, wake flags, port IDs, and rate sections.
- Key data structures:
  - `struct rtw_dev` is the top-level device object holding bus ops, chip definition, firmware state, efuse, security CAM, PHY/DM state, coexistence, work items, completions, and embedded bus-private storage `priv[]`.
  - `struct rtw_chip_info` and `struct rtw_chip_ops` define the chip abstraction boundary: firmware names, table pointers, FIFO sizes, capability flags, and all chip-specific callbacks.
  - `struct rtw_hal`, `struct rtw_dm_info`, `struct rtw_efuse`, `struct rtw_coex`, `struct rtw_sta_info`, and `struct rtw_vif` carry most mutable runtime state used by the rest of the driver.
  - Power, SAR, firmware-coredump, tx-power, and RF-table representations are all formalized here for cross-file sharing.
- Dependencies/integration: includes mac80211, firmware, workqueue, bitfield, average, and local `util.h`/`hci.h`; almost every `.c` file in this subset depends on these declarations.
- Risks:
  - Many structs are large and stateful; modifications can silently affect memory layout assumptions of `ieee80211_alloc_hw()` private area sizing or `drv_priv` casts.
  - Several bitfield-packed structs (`rtw_phy_cond`, tx power diffs) are endianness-sensitive and assume exact field ordering.
  - Inline helpers like `rtw_acquire_macid()` are non-atomic and rely on higher-level locking discipline.
- Study notes: treat this as the driver’s schema. Understanding `rtw_dev`, `rtw_chip_info`, `rtw_hal`, and `rtw_dm_info` is prerequisite for reading `main.c`, `pci.c`, `phy.c`, and `ps.c`.
