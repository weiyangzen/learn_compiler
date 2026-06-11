# Research: sources/bpf-next/drivers/i2c/busses/i2c-eg20t.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-eg20t.c`
- Purpose: PCI driver for Intel EG20T / LAPIS ML7213/ML7223/ML7831 I2C controllers, supporting one or two channels with interrupt-driven normal-mode transfers.
- Important symbols/configuration: `struct adapter_info` owns up to `PCH_I2C_MAX_DEV` channel instances; module parameters `pch_i2c_speed` and `pch_clk` globally tune timing; the code defines many buffer/EEPROM mode registers but the active transfer path uses normal mode only.
- Dependencies: PCI MMIO, shared IRQ, Linux I2C core, waitqueues, and a global mutex for bus serialization.
- Integration role: probe maps BAR1, instantiates per-channel adapters at `base + 0x100 * channel`, requests one shared IRQ, and each transfer path drives controller registers directly.
- Risks: synchronization is heavily global (`pch_event`, `pch_mutex`, module params), which increases coupling across channels; error recovery reinitializes hardware on arbitration/timeouts; several code paths mention unsupported modes, so the file contains legacy surface area beyond the active implementation.
