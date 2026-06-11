# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/sdio.c`
- Purpose: SDIO transport glue that wraps an SDIO function as an SSB bus host for the b43 driver, including quirk lookup and IRQ dispatch.
- Important symbols/configuration: `B43_SDIO_BLOCK_SIZE` is fixed at 64 bytes; `b43_sdio_quirks[]` maps vendor/device IDs to SSB bus quirks such as `SSB_QUIRK_SDIO_READ_AFTER_WRITE32`; supported SDIO IDs are Broadcom Nintendo Wii and a CGUYS device.
- Dependencies: Linux MMC/SDIO core, `linux/ssb/ssb.h`, `sdio.h`, `b43.h`; functions include `sdio_set_block_size`, `sdio_enable_func`, `sdio_claim_irq`, `ssb_bus_sdiobus_register`, `ssb_bus_unregister`.
- Integration role: `b43_sdio_probe()` parses SDIO CIS tuples to find a chip ID tuple (`HNBU_CHIPID`), configures the function, allocates `struct b43_sdio`, and registers an SSB bus. `b43_sdio_request_irq()`/`free_irq()` provide the IRQ hookup used by the main device driver. The dispatcher drops the SDIO host lock around the actual b43 IRQ handler.
- Risks: tuple parsing assumes the vendor/device info is present in tuple code `0x80` with size 5; absent or malformed tuples abort probing. IRQ dispatch dereferences `sdio->irq_handler_opaque` and `irq_handler` after only status gating, so correct lifetime setup/teardown is critical. Error paths are careful but intertwined with host claim/release ordering.
- Study notes: this file is bridge code, not radio logic. The key design is layering SDIO beneath SSB, because b43 internally expects an SSB-backed core. Releasing the host before invoking the device IRQ handler avoids lock inversion with handler code that may perform SDIO operations.
