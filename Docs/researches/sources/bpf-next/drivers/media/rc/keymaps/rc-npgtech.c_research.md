# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-npgtech.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-npgtech.c`
Purpose: legacy keymap for an `npgtech` remote with many media-center style actions, exposed as `RC_MAP_NPGTECH`. Notable symbols are unusual mappings like `KEY_SWITCHVIDEOMODE`, `KEY_KEYBOARD`, `KEY_GOTO`, and `KEY_MACRO`, which preserve remote labeling more than standard TV semantics. Dependencies and lifecycle are the standard rc-map register/unregister pattern. Risk: several labels are inferred from comments rather than standard IR conventions, so userspace expectations may differ.
