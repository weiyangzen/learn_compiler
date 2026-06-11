# Research: sources/bpf-next/drivers/i2c/busses/i2c-cpm.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cpm.c`
- Purpose: Freescale CPM1/CPM2 I2C bus adapter using CPM parameter RAM, buffer descriptors, and CPM command engine rather than bytewise register I/O.
- Important symbols/configuration: `struct cpm_i2c` owns CPM RAM/register mappings, BD rings, DMA buffers, waitqueue, and adapter state; `CPM_MAXBD=4` and `CPM_MAX_READ=513` hard-cap message count and transfer size via `cpm_i2c_quirks`; DT properties include `fsl,cpm-command`, `clock-frequency`, `linux,i2c-class`, and optional `linux,i2c-index`.
- Dependencies: relies on CPM helpers from `asm/cpm.h` and SoC plumbing (`cpm_muram_alloc`, `cpm_command`, `get_brgfreq`, `cpm_muram_addr`), DMA coherent buffers, OF resource mapping, and Linux I2C core.
- Integration role: `cpm_i2c_xfer()` prepares CPM TX/RX buffer descriptors, starts the CPM engine, waits on interrupt-driven completion, then translates BD status to Linux errno values; probe/setup wires hardware resources and registers a numbered adapter.
- Risks: only four messages per transaction; read path depends on aligned RX DMA buffers and BD state transitions; timeout/error recovery is coarse (`cpm_i2c_force_close()` plus optional errata-specific disable); repeated-start semantics depend on BD flags and `I2C_M_NOSTART`, so this file is tightly coupled to CPM BD behavior.
