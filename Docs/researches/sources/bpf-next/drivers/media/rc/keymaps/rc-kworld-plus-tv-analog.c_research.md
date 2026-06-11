# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-plus-tv-analog.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-kworld-plus-tv-analog.c`
- Purpose: keymap for Kworld Plus TV Analog Lite PCI remotes.
- Important symbols: `kworld_plus_tv_analog[]`, `kworld_plus_tv_analog_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_KWORLD_PLUS_TV_ANALOG`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: comments explicitly describe duplicate/conflicting scancodes between number keys and directional buttons, and the file intentionally omits some mappings because the original disambiguation mechanism is unknown.
