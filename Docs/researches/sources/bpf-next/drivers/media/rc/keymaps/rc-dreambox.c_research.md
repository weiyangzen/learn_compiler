# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dreambox.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dreambox.c`
- Purpose: NEC keymap covering two Dreambox remote families: RC10/RC0/RCU-BT and RC20/RC-BT.
- Important symbols: `dreambox[]`, `dreambox_map`, `RC_PROTO_NEC`, `RC_MAP_DREAMBOX`.
- Dependencies/integration: one map aggregates two address spaces (`0x32xx` and `0x34xx`) under RC-core.
- Risks/study notes: comments mark buttons that are not IR-addressable, so this map intentionally models only the IR-visible subset of hybrid IR/BT remotes.
