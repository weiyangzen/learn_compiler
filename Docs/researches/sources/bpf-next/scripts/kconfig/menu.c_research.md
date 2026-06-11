# Research: sources/bpf-next/scripts/kconfig/menu.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/menu.c`
Purpose: core Kconfig menu-tree construction, normalization, visibility, help, and relation-reporting logic. Key symbols/functions: `rootmenu`, `menu_next()`, `_menu_finalize()`, `rewrite_m()`, `menu_add_*()`, `menu_is_visible()`, `get_relations_str()`, `menu_dump()`. Dependencies: `lkc.h`/`internal.h` types plus expression helpers (`expr_alloc_*`, `expr_transform`, `expr_calc_value`) and symbol helpers (`sym_*`). Integration role: parser builds raw `struct menu`/`struct property` here, then `menu_finalize()` propagates deps, rewrites `m` against `MODULES`, creates automatic submenus, flattens promptless/`if` nodes, and feeds UI/help/search paths used by `nconf`/`qconf`. Risks/study notes: `_menu_finalize()` is the high-value function to study; it mutates parent/next/list links in place, so subtle bugs here affect hierarchy, visibility, `select`/`imply` reverse deps, and tests like `auto_submenu`, `conditional_dep`, and search jump locations.
