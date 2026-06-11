# Research: sources/bpf-next/drivers/tty/vt/consolemap.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/vt/consolemap.c`
- Implements VT translation/unimap handling: built-in translation tables, per-console Unicode-to-glyph maps, inverse translation, and user-facing translation/unimap mutation helpers.
- Important symbols: `translations[]`, `struct uni_pagedict`, `set_translate()`, `inverse_translate()`, `con_set/get_trans_*()`, `con_set/get_unimap()`, `con_set_default_unimap()`, `conv_uni_to_pc()`, `console_map_init()`. It consumes the generated `dfont_*` tables from `conmakehash`.
- Risks/study notes: user copies are intentionally kept outside `console_lock` to avoid faulting under console locking. Complexity is in shared/unshared `uni_pagedict` lifetime, inverse-map caches, and the 16-bit Unicode / max-512-glyph assumptions.
