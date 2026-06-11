# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/radio.h`
- Purpose: public radio-layer API and policy constants.
- Important symbols: default channel, TX antenna modes, interference-mode constants, exported control/calibration functions (`b43legacy_radio_selectchannel`, `...set_txpower_bg`, `...set_interference_mitigation`, NRSSI helpers).
- Dependencies/integration: included by PHY, rfkill, and sysfs code; this is the internal contract for RF programming in b43legacy.
- Risks: header exposes many mutable hardware operations directly, so call sites must already hold the right PHY/radio locks.
- Study notes: use alongside `radio.c` to distinguish policy-level entry points from raw register helpers.
