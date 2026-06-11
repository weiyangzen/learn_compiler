# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-dvd.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-xbox-dvd.c`
Purpose: keymap for the original Xbox DVD remote, exported as `RC_MAP_XBOX_DVD` with dedicated `RC_PROTO_XBOX_DVD`. The table is compact and media-focused: navigation/info, digits, angle/back, prev/next song, stop/rewind/ff/title/pause/play/menu. Integration depends on a protocol-specific decoder rather than generic NEC/RC5 logic. Risk: the map is tightly tied to a niche protocol, so reuse outside Xbox DVD receivers is unlikely.
