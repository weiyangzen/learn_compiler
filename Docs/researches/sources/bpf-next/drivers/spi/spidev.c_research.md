# Research: sources/bpf-next/drivers/spi/spidev.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spi/spidev.c`
Purpose: generic userspace SPI character driver. It exposes `/dev/spidevB.C` nodes and translates `read`, `write`, and `SPI_IOC_*` ioctls into `spi_message` transfers.

Important symbols/configuration:
- Device bookkeeping: `struct spidev_data`, `device_list`, `minors`, `SPIDEV_MAJOR`, `N_SPI_MINORS`, module param `bufsiz`.
- I/O paths: `spidev_read()`, `spidev_write()`, `spidev_message()`, `spidev_ioctl()`, `spidev_compat_ioctl()`.
- Probe/remove: `spidev_probe()`, `spidev_remove()`, `spidev_spi_driver`, `spidev_class`.
- Mode filtering: `SPI_MODE_MASK`; userspace can only modify whitelisted mode bits.

Dependencies:
- SPI core APIs from `spi.c`, userspace copy helpers, char-device registration, OF/ACPI match tables.
- Uses bounce buffers (`tx_buffer`, `rx_buffer`) rather than mapping user memory directly.

Integration role:
- Binds to explicitly allowed SPI device IDs / OF compatibles / ACPI IDs and exposes a raw SPI escape hatch for development and simple userland tooling.
- `spidev_of_check()` intentionally rejects plain `"spidev"` DT compatibles.

Risks:
- Userspace can reconfigure bus parameters per device; on shared buses, wrong mode settings can break other devices.
- All payloads go through fixed-size bounce buffers; large messages fail with `-EMSGSIZE`.
- `spidev_message()` aligns internal buffer consumption to `ARCH_DMA_MINALIGN`, so apparent transfer capacity is lower than raw `bufsiz`.
- This is not a production-quality hardware description path; ACPI table comments and DT checks explicitly warn against using it as the final driver model.

Study notes:
- The ioctl path is the real feature surface; `read`/`write` are simple half-duplex helpers.
- `SPI_IOC_WR_MAX_SPEED_HZ` updates `spidev->speed_hz` but restores `spi->max_speed_hz` after `spi_setup()`, so the stored per-file default matters more than persistent device mutation.
- Probe gating via match-data callbacks is easy to miss and is the main policy mechanism here.
