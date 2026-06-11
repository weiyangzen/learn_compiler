# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.c`
- Purpose: implements the CARL9170 `debugfs` surface. It exposes runtime state, queue contents, firmware/hardware counters, power-save state, VIF inventory, raw register access, and reset/reinit controls to developers.
- Core plumbing is `struct carl9170_debugfs_fops`, which binds per-file read/write callbacks, permissions, optional read buffer sizing, and a required device state. `carl9170_debugfs_read()` and `carl9170_debugfs_write()` enforce `ar->mutex` locking and `CHK_DEV_STATE(...)` gating before touching device state.
- Heavy macro use generates many files cheaply: `DEBUGFS_DECLARE_*`, `DEBUGFS_READONLY_FILE`, `DEBUGFS_HW_TALLY_FILE`, `DEBUGFS_HW_REG_FILE`, `DEBUGFS_QUEUE_DUMP`. This keeps the file declarative but makes control flow harder to inspect.
- Dependencies: kernel debugfs helpers, skb queue APIs, RCU list walking, register helpers such as `carl9170_read_reg`, `carl9170_write_reg`, `carl9170_read_mreg`, PHY helpers like `carl9170_get_noisefloor`, and restart/channel-reset paths.
- Integration role: `carl9170_debugfs_register()` creates files under the driver’s `wiphy->debugfsdir`; `carl9170_debugfs_unregister()` removes the subtree. The exposed files mirror state maintained in `main.c`, `mac.c`, `phy.c`, and firmware/debug statistics from `debug.h`.
- Risks: raw `hw_iowrite32` and `hw_ioread32` allow direct register manipulation; `bug` can force resets and reinit paths. Read handlers often format large transient buffers with fixed-size allocations; truncation is silent. `hw_ioread32` mutates the ring without taking `ring_lock`, even though `debug.h` declares one.
