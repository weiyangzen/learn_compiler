# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-xs.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-cinergy-xs.c`
Purpose: legacy keymap for the Terratec Cinergy Hybrid T USB XS remote, exported as `RC_MAP_TERRATEC_CINERGY_XS`. It mirrors much of the NEC-specific Cinergy XS map but uses short unknown-protocol scancodes and `KEY_AUX` instead of some other multimedia labels. Integration is intended for drivers that do not decode the explicit NEC form. Risk: coexistence with `rc-nec-terratec-cinergy-xs.c` suggests hardware/receiver differences; debugging wrong-map issues should compare these two files directly.
