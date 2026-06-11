# Research: sources/bpf-next/scripts/kconfig/lxdialog/yesno.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/yesno.c`
Purpose: simple ncurses yes/no dialog widget. The main routine `dialog_yesno()` renders prompt and buttons, handles arrow/tab focus movement, resize, and ESC semantics, and returns button/result codes to callers. Dependencies are `dialog.h`. Integration role: `mconf` uses it for exit/save confirmation. Study note: behavior is intentionally minimal and mirrors the return-code style used across the rest of `lxdialog`.
