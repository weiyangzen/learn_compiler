# Research: sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-octeon-core.c`
- Purpose: shared transfer engine for Cavium/Marvell Octeon/ThunderX/OCTEONTX2 TWSI controllers, covering low-level controller mode, high-level controller (HLC), and optional block mode.
- Key symbols/config: interrupt wait helpers (`octeon_i2c_wait()`, `octeon_i2c_hlc_wait()`), status decoding in `octeon_i2c_check_status()`, low-level `octeon_i2c_start/read/write/stop()`, HLC fast paths for <=8-byte/simple combined ops, and block FIFO helpers for larger HLC transfers.
- Dependencies/integration/risk: relies on callbacks and CSR layout from `i2c-octeon-core.h`, plus generic I2C recovery. Major study points are dual-mode operation (`hlc_enabled`, `block_enabled`), broken-IRQ auto-detection switching to polling, and the many message-shape guards that decide between HLC and manual byte protocol.
