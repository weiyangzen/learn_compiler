# Research: sources/bpf-next/drivers/platform/x86/intel/bytcrc_pwrsrc.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/bytcrc_pwrsrc.c`
- Purpose: power-source state/debug driver for Bay Trail Crystal Cove PMIC, with optional `power_supply` registration.
- Important symbols: cached/reset-cleared `resetsrc0`, `resetsrc1`, `wakesrc`; debugfs show helpers; `crc_pwrsrc_psy_get_property()` reports `ONLINE` when USB or DC is present.
- Dependencies/integration: PMIC `regmap`, debugfs, `power_supply`, platform IRQ, firmware property `linux,register-pwrsrc-power_supply`.
- Risks/study notes: clearing `WAKESRC` early is functional, not just diagnostic; comment notes stale bit 0 can turn reboot into poweroff on some tablets.
