# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-eztv.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-eztv.c`
- Purpose: keymap for EZTV remotes with multiple operating modes.
- Important symbols: `eztv[]`, `eztv_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EZTV`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: comments repeatedly show one physical key changing meaning across DVR/DVD/music modes, but the kernel exposes only one Linux keycode per scancode.
