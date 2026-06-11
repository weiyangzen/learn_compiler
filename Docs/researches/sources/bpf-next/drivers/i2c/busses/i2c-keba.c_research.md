# Research: sources/bpf-next/drivers/i2c/busses/i2c-keba.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-keba.c`
- Purpose: KEBA FPGA I2C controller driver with a hardware semaphore (`IN_USE`) and optional direct-control bus recovery logic.
- Important symbols/config: `struct ki2c` owns MMIO base, adapter, auxiliary-device context, and a table of auto-created child clients; transfer helpers are explicit start/repeated-start/read/write/stop sequences.
- Dependencies/integration: auxiliary bus (`keba.i2c`), KEBA-specific auxdev metadata (`struct keba_i2c_auxdev`), optional direct-control capability bits (`KI2C_CAPABILITY_DC`), and dynamic client registration via `i2c_new_scanned_device()`.
- Risks/study notes: repeated start is intentionally limited to reads; bus reset can be bitwise or bytewise, with bytewise recovery explicitly unsafe for some EEPROM failure cases; the controller is shared with “non Linux processors”, so semaphore behavior is part of correctness, not just performance.
