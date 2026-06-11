# Research: sources/bpf-next/scripts/kconfig/mnconf-common.c

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/mnconf-common.c`
Purpose: shared jump-key support for menuconfig/nconfig-style search result navigation. Key symbols/functions: global `jump_key_char`, `next_jump_key()`, `handle_search_keys()`, `get_jump_key_char()`. Dependencies: `list_head`, `struct jump_key`, `struct search_data`, and menu pointers from surrounding Kconfig UI code. Integration role: assigns visible results keys `'1'..'9'` cyclically and maps pressed digit keys back to `struct menu *` targets in scroll windows. Risks/study notes: only supports nine jump slots per visible window region and relies on byte offsets into rendered help/search text; correctness depends on producer/consumer agreement with `menu.c` search output.
