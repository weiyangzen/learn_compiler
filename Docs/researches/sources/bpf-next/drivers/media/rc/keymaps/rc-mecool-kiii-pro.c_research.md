# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kiii-pro.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-mecool-kiii-pro.c`
- Purpose: NEC keymap for the Mecool Kiii Pro remote.
- Important symbols: `mecool_kiii_pro[]`, `mecool_kiii_pro_map`, `RC_PROTO_NEC`, `RC_MAP_MECOOL_KIII_PRO`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: closely related to the Kii Pro map but not identical; keeping separate files avoids address/semantics drift between near-clone remotes.
