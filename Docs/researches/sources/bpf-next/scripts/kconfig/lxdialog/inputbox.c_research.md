# Research: sources/bpf-next/scripts/kconfig/lxdialog/inputbox.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/inputbox.c`
Purpose: ncurses text-entry widget for integer/hex/string prompts and save/load filename entry. The core routine `dialog_inputbox()` manages inline editing, cursor movement, scrolling within the input field, button focus (`Ok`/`Help`), and resize/ESC handling, storing results in global `dialog_input_result`. Dependencies are `dialog.h` and ncurses. Integration role: reused by `mconf` for editable Kconfig values and file prompts. Risks/study notes: editing is manual byte-oriented logic with fixed `MAX_LEN`, so multibyte locale input is not handled.
