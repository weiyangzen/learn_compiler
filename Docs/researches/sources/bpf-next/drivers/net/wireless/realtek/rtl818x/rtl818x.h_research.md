# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl818x.h

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl818x.h`
Purpose: Shared register map and common RF/descriptor definitions for multiple Realtek RTL818x drivers.

Important symbols/configuration:
- `struct rtl818x_csr` models the hardware CSR block, including many unions for chip-family-specific register reuse.
- Defines command bits, interrupt bits, TX/RX config flags, EEPROM command modes, MSR values, contention settings, RF pin registers, and more.
- Raw-address macros `REG_ADDR1/2/4` and aliases like `SW_3W_DB0`, `SW_3W_CMD1`, `SI_DATA_REG` expose non-struct-mapped registers for RTL8187SE.
- `struct rtl818x_rf_ops` is the cross-driver RF abstraction: `.init`, `.stop`, `.set_chan`, optional `.calc_rssi`.
- `enum rtl818x_tx_desc_flags` and `enum rtl818x_rx_desc_flags` define descriptor bit meanings shared across chips.

Dependencies/integration:
- Included by both RTL8180/8187-family drivers and their RF backends.
- Central ABI-like contract for register offsets and descriptor interpretation.

Risks:
- Extensive union/overlay use means the same offsets have different meanings by chip; callers must already know the active hardware family.
- Address macros rely on a local variable named `priv`, which is convenient but non-obvious and easy to misuse outside current coding style.

Study notes:
- This header is the shared hardware Rosetta stone for the subset. Most “magic” register references in the C files become readable here.
