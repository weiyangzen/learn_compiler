# Research: sources/bpf-next/drivers/mtd/lpddr/lpddr2_nvm.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/lpddr/lpddr2_nvm.c`
- Platform MTD driver for LPDDR2-NVM PCM memories using an “overlay window” register block. Important symbols are the PFOW/OW register offsets, LPDDR2 command opcodes, `struct pcm_int_data`, `ow_enable()`/`ow_disable()`, `lpddr2_nvm_do_op()`, and the MTD ops table `lpddr2_nvm_mtd_info`.
- It depends on `map_info` I/O helpers, MTD core registration, and platform resources for memory plus controller registers. The biggest visible risks are internal width inconsistencies (`BUS_WIDTH` is `0x20` while runtime logic tests `0x0004` for x32/stacked behavior), `mtd->writesize = 1` makes the “single-word program” alignment branch effectively dead, and `lpddr2_nvm_remove()` calls `mtd_device_unregister(dev_get_drvdata(...))` even though probe never stores that drvdata explicitly.
