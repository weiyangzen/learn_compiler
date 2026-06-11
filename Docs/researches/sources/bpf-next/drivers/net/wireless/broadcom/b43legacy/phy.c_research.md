# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/phy.c`
- Purpose: core B43legacy PHY control for legacy B/G radios: register access, bring-up, calibration, LO tuning, TX power control, antenna diversity, and power-save bit management.
- Important symbols: `b43legacy_phy_lock/unlock()` serialize against microcode; `b43legacy_phy_init*()` select revision-specific init flows; `b43legacy_phy_lo_*()` measures and stores local-oscillator compensation; `b43legacy_phy_xmitpower()` adjusts `bbatt/rfatt/txctl1` from TSSI feedback; `b43legacy_phy_init_tssi2dbm_table()` derives the TSSI->dBm map from SPROM PA coefficients or static tables.
- Dependencies/integration: heavily uses MMIO/SHM helpers from `b43legacy.h/main.h`, radio helpers in `radio.c`, ILT programming via `ilt.h`, and bus/SPROM fields on `dev->dev->bus`; this is the central hardware-programming layer used during device init and periodic runtime recalibration.
- Risks: many chip/revision/vendor-specific magic constants, partially documented paths (`FIXME` in power control and LO code), IRQ-sensitive measurement loops with direct register twiddling, and multiple save/restore sequences that can corrupt state if ordering changes.
- Study notes: trace `b43legacy_phy_init()` by `phy->type/rev`; then follow `b43legacy_phy_init_pctl()`, LO measurement (`*_lo_*`), and `b43legacy_phy_xmitpower()` to understand the closed-loop power path.
