# Research: sources/bpf-next/drivers/soc/renesas/pwc-rzv2m.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/pwc-rzv2m.c`
Purpose: Power controller driver for RZ/V2M providing two GPIO-like outputs and optional system power-off support.

Important symbols/configuration: `struct rzv2m_pwc_priv` stores MMIO base, `gpio_chip`, and cached channel-enable bits because the hardware register is write-only. `rzv2m_pwc_gpio_set()` writes BIT16/17 as write-enables plus BIT0/1 payload. `rzv2m_pwc_poweroff()` programs reset/clock/poweroff registers and waits 150 ms. Probe initializes default zero outputs, registers the GPIO chip, and optionally installs a power-off handler if `renesas,rzv2m-pwc-power` is present.

Dependencies/integration: Platform MMIO, GPIO subsystem, and generic system-off handler API.

Risks/study notes: Readback is synthetic from `ch_en_bits`, so state is only accurate if all writes go through this driver. GPIO range is fixed to two outputs; out-of-range writes are rejected only in `direction_output`, not `set`.
