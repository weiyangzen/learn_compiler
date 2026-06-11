# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_spi.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_spi.c`
- SPI transport frontend mirroring the SDIO driver, with a custom `hwbus_priv` that includes a spinlock-backed claim/release protocol, waitqueue, and transport GPIOs.
- The SPI bus ops perform address translation (`SDIO_TO_SPI_ADDR`), endian/word-size adjustments, and raw `spi_sync()` transfers. `cw1200_spi_hwbus_ops` then feeds these operations into the shared core.
- Probe flow sets SPI timing/mode/BPW, acquires optional `reset`/`powerup` GPIOs, powers up the device, subscribes IRQ, and invokes `cw1200_core_probe()`.
- Depends on SPI core, GPIO consumers, platform data, and the common CW1200 core/hwio interface.
- Integration role: this is the alternative transport adapter for the same core protocol and firmware logic.
- Risks/study notes: `cw1200_spi_memcpy_toio()` byteswaps the caller buffer in place even though the parameter is `const void *`, so the transport mutates shared TX memory temporarily. Also, the result of `cw1200_spi_irq_subscribe()` is overwritten by `cw1200_core_probe()` just like the SDIO path, and `gpiod_set_consumer_name(self->reset, "cw1200_wlan_powerup")` appears to target the wrong descriptor.
