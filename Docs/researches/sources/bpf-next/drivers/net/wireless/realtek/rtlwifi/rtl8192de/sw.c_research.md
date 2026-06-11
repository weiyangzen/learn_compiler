# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.c

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192de/sw.c`
- Purpose: software/HAL registration unit for the PCI 8192DE driver, including firmware request setup, module parameters, PCI IDs, and exported `rtl_hal_ops`.
- Important symbols/config: `rtl8192de_hal_ops`, `rtl92de_hal_cfg`, firmware name `rtlwifi/rtl8192defw.bin`, PCI IDs `0x8193` and `0x002B`, default mod params (`sw_crypto`, IPS/LPS, ASPM, debug knobs), and global spinlocks for shared power/firmware/efuse coordination.
- Dependencies: many local ops implementations from `hw.c`, `phy.c`, `trx.c`, LED, DM, and shared rtl8192d/common helpers.
- Integration role: this is the module glue that binds hardware-specific callbacks into the generic rtlwifi PCI framework.
- Risks: asynchronous firmware request and manually managed firmware buffer require correct lifetime handling; dual-MAC mode alters RX buffer sizing and AMSDU behavior in ways easy to miss.
- Study notes: read `rtl8192de_hal_ops` first to locate the active implementation file for each lifecycle hook.
