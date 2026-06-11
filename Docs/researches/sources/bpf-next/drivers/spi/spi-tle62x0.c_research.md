# Research: sources/bpf-next/drivers/spi/spi-tle62x0.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-tle62x0.c`
- Purpose: simple SPI client driver for Infineon TLE62x0 output driver chips, exposing GPIO-like control and diagnostic status through sysfs attributes.
- Important symbols: `struct tle62x0_state` holds the SPI device, mutex, GPIO count/state, and small TX/RX staging buffers. `tle62x0_write()` serializes the current output bitmap; `tle62x0_read()` issues a full-duplex diagnostic read; `tle62x0_status_show()` decodes 2-bit per-channel fault state.
- Configuration details: supports either 8 or 16 GPIO outputs depending on platform data (`struct tle62x0_pdata`). Sysfs files are hard-coded as `gpio1`..`gpio16` plus `status_show`.
- Dependencies/integration: this is a SPI peripheral driver, not a controller driver. It depends on platform data from `linux/spi/tle62x0.h`, sysfs device attributes, and synchronous SPI APIs (`spi_write`, `spi_sync`).
- Risks: interface is legacy-style sysfs and platform-data driven rather than DT/ACPI. `to_gpio_num()` can return `-1`, but callers do not visibly guard against that before shifting; in practice it depends on only registered attributes calling into it. `status_show` naming is unusual compared with typical `status`.
- Study notes: this file is structurally different from the others in the work item: it is a device/function driver sitting on SPI, not a SPI master/controller implementation.
