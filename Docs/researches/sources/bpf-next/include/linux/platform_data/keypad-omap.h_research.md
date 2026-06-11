# Research: sources/bpf-next/include/linux/platform_data/keypad-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/keypad-omap.h`
Purpose: legacy OMAP keypad platform data plus ghost-key grouping helpers. Key symbols: `struct omap_kp_platform_data`, `GROUP_SHIFT`, `GROUP_0..3`, `GROUP_MASK`, compile-time `#error` if group bits collide with `KEY_MAX`. Depends on `matrix_keypad.h`; integration role is feeding matrix geometry/keymap and optional debouncing/repeat into the old keypad driver. Risks/study: non-OMAP1 builds intentionally warn to migrate to `matrix-keypad`; group encoding depends on `KEY()` internals, so it is fragile by design.
