# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-defs.c

Source group: `group-002271-8bf902a67c87`
Grouped report: `Docs/researches/groups/group-002271-8bf902a67c87_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-ctrls-defs.c`
- Purpose: static control metadata registry. It maps control IDs to menu strings, integer menus, human-readable names, default type/range/flag settings, and special control-class behavior.
- Important symbols: `v4l2_ctrl_get_menu()`, `v4l2_ctrl_get_int_menu()`, `v4l2_ctrl_get_name()`, `v4l2_ctrl_fill()`.
- Dependencies: V4L2 control ID/type definitions from `media/v4l2-ctrls.h`. No private control-framework internals are used here.
- Integration role: feeds control creation in `v4l2-ctrls-core.c`. `v4l2_ctrl_new_std*()` and `v4l2_ctrl_new_custom()` rely on this file to infer default names, types, ranges, and flags for standard controls.
- Risks: this is effectively part of the uAPI contract. Wrong menu ordering, wrong names, or wrong default flags/ranges would leak directly to userspace and alter framework behavior. The large `switch` tables require maintenance discipline when new control IDs are added.
- Study notes: `v4l2_ctrl_fill()` is the key entry point; it first decides control type, then applies extra flags/read-only/write-only/slider/update semantics. Menu tables and names are plain data but are ABI-relevant from userspace’s perspective.
