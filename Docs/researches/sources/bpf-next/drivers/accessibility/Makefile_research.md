# Research: sources/bpf-next/drivers/accessibility/Makefile

Source group: `group-001016-6d8136069d74`
Grouped report: `Docs/researches/groups/group-001016-6d8136069d74_research.md`

## `sources/bpf-next/drivers/accessibility/Makefile`
- Build dispatcher for the accessibility subtree.
- `braille/` is always descended into via `obj-y`, while `speakup/` is only included when `CONFIG_SPEAKUP` is enabled.
- Important nuance: unconditional descent into `braille/` is still safe because the braille subdir Makefile itself is config-gated at object level.
