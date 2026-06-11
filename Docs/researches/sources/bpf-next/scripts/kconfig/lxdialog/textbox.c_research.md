# Research: sources/bpf-next/scripts/kconfig/lxdialog/textbox.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/textbox.c`
Purpose: scrollable ncurses text viewer for help/readme/search results. Key routines are `back_lines()`, `get_line()`, `print_page()`, `print_position()`, `refresh_text_box()`, and `dialog_textbox()`, which supports vertical/horizontal scrolling plus an optional extra-key callback. Dependencies are `dialog.h`. Integration role: used by `mconf` to display README/help and searchable symbol relation output. Risks/study notes: state is held in file-scope globals (`buf`, `page`, `hscroll`, etc.), line handling truncates at `MAX_LEN`, and scrolling is byte-based.
