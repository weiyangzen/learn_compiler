# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-imon-mce.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-mce.c`
- Purpose: RC6 MCE keymap for iMON/Antec Veris hardware-decoded Windows Media Center remotes.
- Important symbols: `imon_mce[]`, `imon_mce_map`, `RC_PROTO_RC6_MCE`, `RC_MAP_IMON_MCE`.
- Dependencies/integration: depends on hardware already decoding RC6 into scancodes; RC-core only performs map lookup.
- Risks/study notes: many duplicate semantic entries exist because different receivers decode the same physical buttons differently; comments call this out explicitly.
