# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-gotview7135.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-gotview7135.c`
- Purpose: keymap for GotView 7135 remotes.
- Important symbols: `gotview7135[]`, `gotview7135_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_GOTVIEW7135`.
- Dependencies/integration: RC-core map registration.
- Risks/study notes: includes unusual `KEY_F21`-`KEY_F24` assignments for timeshift modes, so userspace must know these function-key bindings or remap them.
