# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-digitainer.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-digitainer.c`
- Purpose: RF keymap for a Medion X10 Digitainer variant with a scrollwheel.
- Important symbols: `medion_x10_digitainer[]`, `medion_x10_digitainer_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10_DIGITAINER`.
- Dependencies/integration: RC-core map for non-IR/X10 RF scancodes.
- Risks/study notes: scrollwheel notches are compressed to one-step key events with comments documenting the range; file also includes fallback mappings for buttons absent on this remote but present on related X10 variants.
