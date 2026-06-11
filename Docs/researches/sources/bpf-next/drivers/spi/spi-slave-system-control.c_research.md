# Research: sources/bpf-next/drivers/spi/spi-slave-system-control.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-slave-system-control.c`
- Purpose: minimal SPI target handler that asynchronously receives a 16-bit command and triggers reboot/poweroff/halt/suspend actions.
- Important symbols: `CMD_REBOOT`, `CMD_POWEROFF`, `CMD_HALT`, `CMD_SUSPEND`; `struct spi_slave_system_control_priv` stores a persistent `spi_message`, single `spi_transfer`, and big-endian command buffer; completion callback decodes `cmd` then resubmits.
- Dependencies/config: depends on SPI target async API (`spi_async`, `spi_target_abort`), reboot/power APIs (`kernel_restart`, `kernel_power_off`, `kernel_halt`), and suspend API `pm_suspend(PM_SUSPEND_MEM)`.
- Integration role: acts as a simple target-side protocol consumer, continuously keeping one 2-byte receive transfer armed until removal or async failure.
- Risks/study notes: no authentication or rate limiting is present; command handling occurs directly in completion context and can power-cycle the system immediately; only `msg.status` errors terminate the loop.
