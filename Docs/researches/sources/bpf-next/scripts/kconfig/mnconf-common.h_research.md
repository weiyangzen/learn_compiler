# Research: sources/bpf-next/scripts/kconfig/mnconf-common.h

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/mnconf-common.h`
Purpose: header for the shared search/jump-key helpers used by ncurses frontends. Key declarations: `struct search_data`, extern `jump_key_char`, and prototypes for `next_jump_key()`, `handle_search_keys()`, `get_jump_key_char()`. Dependencies: `list_types.h` and a forward-visible `struct menu`. Integration role: thin ABI surface between `menu.c` relation rendering and `nconf` search UI. Risks/study notes: `struct menu` is not declared here, so inclusion order matters.
