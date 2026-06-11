# Research: sources/bpf-next/drivers/i2c/busses/i2c-bcm-iproc.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-bcm-iproc.c`
- Purpose: Broadcom iProc I2C driver with master FIFO-based transfers, optional slave mode, optional indirect IDM access for NIC variants, IRQ or polling completion, and suspend/resume handling.
- Important symbols/config: large register map, `bcm_iproc_i2c_xfer_internal()`, `bcm_iproc_i2c_xfer_wait()`, `bcm_iproc_i2c_check_status()`, slave init/ISR/tasklet path, `M_TX_RX_FIFO_SIZE=64`, `M_RX_MAX_READ_LEN=255`, DT `clock-frequency`, NIC-only `brcm,ape-hsls-addr-mask`.
- Dependencies/integration: integrates with OF match data to distinguish `IPROC_I2C` vs `IPROC_I2C_NIC`; exposes slave support unless NIC disables `reg_slave/unreg_slave`; uses completion + IRQ if present, else explicit polling.
- Risks/study notes: slave receive path is deferred to a tasklet to cap interrupt work; `bcm_iproc_algo` is mutated at probe time for NIC devices, so behavior depends on match path; master and slave interrupt masks share a single register bank, making ordering/cleanup important.
