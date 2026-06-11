# Research: sources/bpf-next/drivers/i2c/busses/i2c-synquacer.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-synquacer.c`
- Purpose: Socionext SynQuacer master I2C driver implementing a register-level state machine around start/read/write interrupt phases, with ACPI/DT bus-speed support.
- Important symbols/config: `struct synquacer_i2c` tracks current message sequence, PCLK-derived timing, timeout, and FSM state (`STATE_START/READ/WRITE`); `synquacer_i2c_hw_init()` computes CCR/CSR from `pclkrate` and `speed_khz`; `synquacer_i2c_master_start()` emits start or repeated-start; `synquacer_i2c_isr()` advances byte-level reads/writes, handles ACK/arbitration errors, and stops/completes transfers; `calc_timeout_ms()` scales timeout to aggregate message length.
- Dependencies/integration: Uses optional `pclk` clock or firmware-provided `socionext,pclk-rate`, ACPI bus speed discovery, platform IRQ/MMIO, and the core I2C master interface.
- Risks/study notes: Many failures collapse to `-EAGAIN`, which then trigger retries/reset in `synquacer_i2c_xfer()`. The ISR uses `DAR` both for address and data payload, so reading state transitions carefully is important. Timing math and `WAIT_PCLK()` delays are hardware-synchronization assumptions worth validating if behavior changes.
