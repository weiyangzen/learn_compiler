# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.c`
- Purpose: radio-side control for channel selection, TX power, NRSSI calibration, interference mitigation, and low-level RF register access.
- Important symbols: `b43legacy_radio_read16/write16()` implement PHY-type-specific radio addressing; `b43legacy_radio_selectchannel()` programs channel/frequency and Japan/channel-14 quirks; `b43legacy_radio_init2050()` calibrates 2050 radios; `b43legacy_calc_nrssi_*()` and mitigation enable/disable routines implement interference handling.
- Dependencies/integration: tightly coupled to `phy.c` state (`phy->rev`, `gmode`, loopback gain, attenuation) and to ILT/SHM/MMIO helpers; called during bring-up, RF changes, runtime power tuning, and sysfs interference controls.
- Risks: extensive register save/restore stacks, deep revision branching, and stateful mitigation logic; mistakes here can break receive thresholds, LO compensation, or RF power without immediate compile-time signals.
- Study notes: follow three clusters separately: channel/power programming, NRSSI calibration, and interference mitigation stack save/restore.
