# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim-2.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-terratec-slim-2.c`
Purpose: NEC keymap for the smaller 6x3 TerraTec slim remote, registered as `RC_MAP_TERRATEC_SLIM_2`. The table is intentionally tiny: mute, volume/channel, digits, zoom, again, and `KEY_POWER2`. Integration is simple and likely used by USB stick drivers bundling this remote. Risk: minimal key coverage means higher-level apps must not assume navigation/media keys exist.
