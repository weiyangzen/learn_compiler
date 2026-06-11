# Research: sources/bpf-next/include/uapi/linux/kd.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kd.h`
Purpose: large console/keyboard/display ioctl ABI for VT and KD subsystems. Important symbols: font ioctls and structs (`consolefontdesc`, `console_font_op`), LED/mode constants, screen/unicode mapping structs, keyboard mode/meta/LED ioctls, key translation tables, accent tables, keycode mapping, repeat-rate struct, and many magic ioctl numbers. Dependencies/integration: depends on `__user` annotations and basic types; integrates with virtual console, VGA/text mode, keyboard translation, and low-level display/font operations. Risks/study notes: this is old, broad, stateful ABI with many overlapping legacy paths; several structs contain user pointers and fixed-size buffers, so compat-width and bounds handling are central.
