# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-videostrong-kii-pro.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-videostrong-kii-pro.c`
Purpose: NEC keymap for the Videostrong KII Pro STB remote, registered as `RC_MAP_KII_PRO`. It mixes Android/STB and DVR semantics: colors, back/forward, prev/next song, PVR/EPG/info/subtitle/audio, home/TV/appselect/vendor(mouse), pageup/down, digits, and web/backspace keys. Integration is for set-top-box IR receivers. Risk: comments explicitly question some mappings (`KEY_FAVORITES` vs `KEY_F5`, `KEY_ENTER` vs `KEY_OK`, pageup/down vs channel up/down), so some assignments are approximate.
