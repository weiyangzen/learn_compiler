# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-flyvideo.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-flyvideo.c`
- Purpose: keymap for FlyVideo remotes.
- Important symbols: `flyvideo[]`, `flyvideo_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_FLYVIDEO`.
- Dependencies/integration: RC-core registration module.
- Risks/study notes: the unlabeled `0x0a` key is mapped to `KEY_ANGLE` with a comment that it “may be used as the PAUSE button”, so this table has at least one uncertain assignment.
