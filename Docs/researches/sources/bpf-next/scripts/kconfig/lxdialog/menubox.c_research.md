# Research: sources/bpf-next/scripts/kconfig/lxdialog/menubox.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lxdialog/menubox.c`
Purpose: ncurses menu widget for hierarchical Kconfig browsing. Important functions are `do_print_item()`, `print_arrows()`, `print_buttons()`, `do_scroll()`, and `dialog_menu()`, which handles hotkeys, scrolling, paging, special action returns (`help`, `search`, `toggle hidden`, `y/n/m`), and persisted scroll position. Dependencies are `dialog.h` and the shared item list. Integration role: this is the main browser control behind `menuconfig`. Risks/study notes: return codes are overloaded with semantic actions, making caller coordination important; visual layout assumes relatively wide terminals.
