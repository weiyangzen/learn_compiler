# Research: sources/bpf-next/drivers/input/keyboard/tegra-kbc.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/tegra-kbc.c`
Full-featured Tegra matrix keyboard controller driver with programmable pin mux, FIFO event parsing, optional ghost filtering, timer-based continuous polling after a keypress interrupt, and special suspend/wakeup handling. The main flow is DT parsing of row/col pin lists, hardware init in `tegra_kbc_start()`, FIFO-to-key translation in `tegra_kbc_report_keys()`, and suspend logic that switches from FIFO interrupts to keypress wake interrupts. Integration is OF-only for Tegra20/30/114 and depends on matrix-keymap, clock, and reset frameworks; visible study note is that fields such as `keymap_data`, `use_fn_map`, and `wakeup_key` are declared but not populated in this snippet, so those branches appear inactive here.
