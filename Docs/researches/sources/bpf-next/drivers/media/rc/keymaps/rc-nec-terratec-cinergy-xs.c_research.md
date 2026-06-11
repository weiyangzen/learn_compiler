# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-nec-terratec-cinergy-xs.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-nec-terratec-cinergy-xs.c`
Purpose: NEC-protocol keymap for two Terratec Cinergy XS remote variants, both exposed under `RC_MAP_NEC_TERRATEC_CINERGY_XS`. The table mixes 16-bit-like codes (`0x14xx`) and extended codes (`0x04ebxx`) to cover grey/orange and black remotes in one map. Dependencies are only `rc-map.h`/module init registration. Risk: merging two physical remotes into one namespace is convenient, but overlapping semantics or future device-specific quirks would need driver-side discrimination rather than map-level changes.
