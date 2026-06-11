# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-zx-irdec.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-zx-irdec.c`
Purpose: NEC keymap for the ZTE/Sanechips `zx-irdec` receiver, registered as `RC_MAP_ZX_IRDEC`. It maps digits, delete/mode, channel/volume/page controls, transport, navigation/menu/back/appselect/info/function keys, audio/mute/dot/setup/power. Integration is for SoC IR decode hardware using rc-core. Risk: several buttons are generic function/app keys, meaning user-visible behavior depends on platform conventions more than on the driver.
