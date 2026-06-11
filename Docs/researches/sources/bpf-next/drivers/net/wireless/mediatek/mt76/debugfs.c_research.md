# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/debugfs.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/debugfs.c`
- Purpose: generic debugfs helpers for mt76 devices, exposing register access, queue state, NAPI threading, and EEPROM/OTP blobs.
- Important symbols/config: `fops_regval`, `fops_napi_threaded`, `mt76_queues_read`, `mt76_register_debugfs_fops`, and `mt76_seq_puts_array`; `regidx` selects the MMIO register address used by `regval`.
- Dependencies/integration/risk/study: depends on debugfs, seq_file, and device-mode helpers like `mt76_is_mmio`. It provides a shared diagnostics surface across mt76 families. Primary risk is that `regval` is raw read/write access into device registers and uses `_unsafe` debugfs files, so it is powerful but easy to misuse during live debugging.
