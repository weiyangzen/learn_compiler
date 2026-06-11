# Research: sources/bpf-next/drivers/input/keyboard/samsung-keypad.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/samsung-keypad.c`
Samsung matrix keypad platform driver with DT parsing, runtime PM, and explicit row/column scanning by driving `KEYIFCOL` and sampling `KEYIFROW`. Important structure is `samsung_chip_info` for SoC-specific `column_shift`, `samsung_keypad_parse_dt()` for keymap construction, and start/stop/suspend paths that coordinate clocking, IRQ masking, and wakeup enable. Integration is through OF compatibles `samsung,s3c6410-keypad` / `samsung,s5pv210-keypad` or platform ids; risks are the fairly intricate IRQ/poll-stop synchronization and the unusual manual `devm_kfree()` cleanup of DT-derived platform data at the end of probe.
