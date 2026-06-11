# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-imon-rsc.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-rsc.c`
- Purpose: NECX keymap for iMON RSC remotes.
- Important symbols: `imon_rsc[]`, `imon_rsc_map`, `RC_PROTO_NECX`, `RC_MAP_IMON_RSC`.
- Dependencies/integration: RC-core keymap; comments note the directional “stick” uses its own protocol and is handled elsewhere by a BPF decoder.
- Risks/study notes: this file deliberately excludes stick-direction decoding beyond regular buttons, so full remote behavior is split across kernel/userspace components.
