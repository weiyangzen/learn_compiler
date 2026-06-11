# Research: sources/bpf-next/drivers/i2c/busses/i2c-mv64xxx.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mv64xxx.c`
- Purpose: Marvell/Allwinner-compatible I2C controller driver with both classic bytewise FSM mode and a hardware “bridge/offload” engine for short transfers.
- Core architecture: `mv64xxx_i2c_data` stores FSM state/action, per-transfer counters, register-layout indirection, PM/runtime state, and optional offload/recovery features. The FSM uses controller status codes to choose actions like `SEND_ADDR_1`, `SEND_DATA`, `RCV_DATA_STOP`, `SEND_STOP`.
- Standard path: `mv64xxx_i2c_xfer_core()` either runs the interrupt/polling FSM (`mv64xxx_i2c_execute_msg()`) or the bridge engine (`mv64xxx_i2c_offload_xfer()`). Atomic transfers disable interrupts and poll `mv64xxx_i2c_intr()` manually.
- Offload path: only handles one message or write-then-read pairs where each message length is 1..8 bytes; data goes through bridge TX/RX registers and dedicated bridge interrupt/status bits.
- Configuration/dependencies: DT or platform data determine clock divisors, register layout (`mv64xxx` vs `sun4i`), optional reset, errata delay, inverted IRQ-clear behavior, runtime PM, pinctrl-backed bus recovery, and autosuspend.
- Risks: the code mixes two execution engines plus an atomic polling mode, so state handling is easy to get wrong. Offload applicability is intentionally narrow; unsupported patterns silently fall back to the slower FSM. Unexpected controller status resets hardware and returns `-EAGAIN`, which can mask deeper hardware issues.
- Study notes: this is a strong example of a Linux bus driver that layers protocol FSM, optional hardware offload, runtime PM, and bus recovery in one file.
