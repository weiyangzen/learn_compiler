# Research: sources/bpf-next/scripts/kconfig/nconf.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/nconf.c`
Purpose: full ncurses `nconfig` frontend for browsing/editing Kconfig trees, including help, search, save/load, and choice/string dialogs. Key symbols/functions: global help/instruction texts, `struct mitem`, `build_conf()`, `selected_conf()`, `conf_choice()`, `conf_string()`, `search_conf()`, `process_special_keys()`, `do_match()`, `main()`. Dependencies: ncurses/menu/panel APIs via `nconf.h`, Kconfig core via `lkc.h`, and search jump helpers via `mnconf-common.h`. Integration role: renders `struct menu` trees from `menu.c`/`symbol.c`, updates symbols with `sym_set_*`, and persists configs through `conf_read()`/`conf_write()`. Risks/study notes: lots of mutable global UI state (`current_menu`, `items_num`, search state, `dialog_input_result`); menu item strings are fixed 256-byte buffers; `build_conf()` is the main bridge from Kconfig semantics to UI presentation and is worth studying with `menu_is_visible()`.
