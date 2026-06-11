# Research: sources/bpf-next/drivers/media/pci/pt3/pt3_i2c.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt3/pt3_i2c.c`
- Purpose: PT3 custom I2C engine driver, translating Linux `i2c_msg`s into a nibble-encoded command stream executed by FPGA logic and on-card ROM microprograms.
- Important symbols/config: command memory addresses (`PT3_CMD_ADDR_*`), I2C status bits, `enum ctl_cmd`, command-buffer builders (`put_start`, `put_byte_write`, `put_byte_read`, `put_stop`), transaction executor `send_i2c_cmd()`, and public entrypoints `pt3_i2c_master_xfer()`, `pt3_init_all_demods()`, `pt3_init_all_mxl301rf()`.
- Dependencies/integration: depends on `pt3_board->regs[]` and `pt3_i2cbuf` from `pt3.h`; registered as the Linux adapter algo in `pt3.c`; hidden ROM scripts are invoked for bulk demod/tuner init.
- Risks/study notes: readback data for read messages is copied sequentially from internal RAM after command execution; `I2C_M_RECV_LEN` is explicitly unsupported; command packing assumes enough internal buffer space for the translated sequence.
