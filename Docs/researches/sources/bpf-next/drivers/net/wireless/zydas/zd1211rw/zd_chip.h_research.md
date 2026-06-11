# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_chip.h`
- Purpose: central hardware ABI header for the ZD1211 family: register map, EEPROM/firmware layout, chip state, I/O helpers, LED/beacon/multicast helpers, and public chip APIs.
- Important symbols/configuration: `CTL_REG()`, `E2P_DATA()`, `FWRAW_DATA()`, hundreds of `ZD_CR*`/`CR_*` register constants, rate/filter/interrupt bitfields, `struct zd_chip`, `struct zd_mc_hash`, and inline locked I/O helpers.
- Dependencies/integration: includes mac80211, `zd_rf.h`, and `zd_usb.h`; this is the glue contract shared by MAC, RF, and USB layers.
- Risks: constants are hardware-protocol-critical; comments document non-obvious semantics like `UNLOCK_PHY_REGS`; `struct zd_chip` bitfields mirror EEPROM-derived capabilities and drive runtime behavior, so layout/meaning drift would be costly.
- Study notes: control registers are modeled as 8-bit hardware registers at word-spaced addresses; firmware register offsets are indirect via `FWRAW_REGS_ADDR`; multicast hash logic always preserves broadcast reception via bit 63.
