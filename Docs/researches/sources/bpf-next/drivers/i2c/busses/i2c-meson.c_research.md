# Research: sources/bpf-next/drivers/i2c/busses/i2c-meson.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-meson.c`
- Purpose: Amlogic Meson token-based I2C master driver where transfers are encoded into hardware token lists and processed in 8-byte chunks.
- Important symbols/config: `struct meson_i2c` tracks current message, position/count, token buffers, and completion; token enums (`TOKEN_START`, `TOKEN_SLAVE_ADDR_*`, `TOKEN_DATA[_LAST]`, `TOKEN_STOP`) model the controller ABI; SoC-specific clock divider setup is abstracted via `struct meson_i2c_data`.
- Dependencies/integration: platform/DT driver with clock input, IRQ plus `xfer_atomic` polling path, firmware-timing parsing, and compatible-specific clock divider callbacks for Meson6 vs GXBB/AXG.
- Risks/study notes: chunking is limited to 8 data bytes at a time, so large messages depend on repeated token programming; correctness depends on IRQ/poll completion clearing `REG_CTRL_START` and harvesting read data at the right time; `I2C_M_IGNORE_NAK` is wired into controller ACK-ignore behavior and can materially change bus error handling.
