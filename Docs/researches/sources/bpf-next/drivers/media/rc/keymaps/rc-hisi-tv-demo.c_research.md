# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-tv-demo.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-hisi-tv-demo.c`
- Purpose: NEC keymap for a HiSilicon TV demo board remote.
- Important symbols: `hisi_tv_demo_keymap[]`, `hisi_tv_demo_map`, `RC_PROTO_NEC`, `RC_MAP_HISI_TV_DEMO`.
- Dependencies/integration: standard map registration.
- Risks/study notes: includes `BTN_1`/`BTN_2`, unusual in remote maps; indicates some remote controls are treated partly like generic buttons rather than strictly media keys.
