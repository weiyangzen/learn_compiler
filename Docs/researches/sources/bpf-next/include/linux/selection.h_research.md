# Research: sources/bpf-next/include/linux/selection.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/selection.h`
- Purpose: console selection/cut-paste interface between VT, console, tty, and selection code.
- Important symbols/configuration: exports selection control (`clear_selection`, `set_selection_user/kernel`, `paste_selection`, `sel_loadlut`), mouse reporting hooks, glyph/screen access helpers, console cursor XY helpers, and unicode screen copy helpers. Also exposes global console palette tables and `console_blanked`.
- Dependencies/integration/risk/study notes: integrates tightly with `tty_struct`, `vc_data`, VT buffer code, and console screen memory helpers. Risks are legacy console coupling, global mutable palette state, and mixed user/kernel entrypoints around selection structures. Study the user/kernel selection setters and `vc_*` screen helpers first.
