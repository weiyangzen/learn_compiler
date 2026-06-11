# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/reg.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/reg.h`
Purpose: master register map and bitfield constant header for RTL8723AE MAC/BB/RF/EFUSE/interrupt/security domains.

Important symbols/configuration:
- MMIO register addresses: `REG_*` spans system control, DMA, queue descriptors, beacon timing, security CAM, BB, RF, USB/PCI glue.
- Network mode/rate/interrupt constants: `MSR_*`, `RATR_*`, `RATE_*`, `PHIMR_*`, `IMR_*`.
- Security constants: `CAM_*`, `SCR_*`, `TOTAL_CAM_ENTRY`.
- EEPROM/efuse constants: offsets, defaults, OEM IDs, channel plans.
- Power and clock bits: `FEN_*`, `APFM_*`, `SUS_HOST`, `TRP_VAUX_EN`, `BT_FUNC`.
- BB/RF register offsets and masks used throughout PHY/RF code.

Dependencies:
- Used almost everywhere in this subset.

Integration role:
- This is the hardware programming vocabulary for the entire driver.
- Also encodes many cross-layer policy constants such as interrupt masks, tx-power defaults, and CAM semantics.

Risks:
- Extremely dense and partly duplicated; repeated macro names/defaults increase maintenance risk.
- Contains some aliasing and overlapping naming (`RCR_*` and shorter aliases like `AAP`, `ACF`, etc.).
- Magic numeric hardware contract; any divergence from silicon docs is hard to detect here.

Study notes:
- Split mentally into domains: system/power, TX/RX DMA, beacon/QoS, security, efuse, BB, RF.
- Many hard-coded addresses in `.c` files could potentially be replaced by missing macros from here.
