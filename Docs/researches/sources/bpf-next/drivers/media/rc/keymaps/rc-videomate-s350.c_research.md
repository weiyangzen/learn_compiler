# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-s350.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videomate-s350.c`
Purpose: legacy keymap for the Videomate S350 remote, registered as `RC_MAP_VIDEOMATE_S350`. It combines TV/DVD/radio/media transport, digits, setup/EPG, navigation, subtitle/language/channel surf, snapshot, and two letter keys `KEY_A`/`KEY_B`. Integration is unchanged from other rc-map modules. Risk: several mappings are product-UX specific rather than protocol-driven, especially around TV/Video, SURF, and the letter keys.
