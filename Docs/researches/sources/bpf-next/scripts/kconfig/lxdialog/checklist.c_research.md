# Research: sources/bpf-next/scripts/kconfig/lxdialog/checklist.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/checklist.c`
Purpose: ncurses checklist/radiolist widget used for Kconfig choice selection. Important functions are `print_item()`, `print_arrows()`, `print_buttons()`, and `dialog_checklist()` which handles scrolling, selection, help, resize, and ESC logic using the shared item list API from `dialog.h`. Dependencies are ncurses and `dialog.h`; integration role is the radiolist UI primitive used by `mconf`. Risks/study notes: it allocates per-render temporary strings, relies on global item iteration state, and navigation behavior is tightly coupled to tag conventions like `'X'` and `':'`.
