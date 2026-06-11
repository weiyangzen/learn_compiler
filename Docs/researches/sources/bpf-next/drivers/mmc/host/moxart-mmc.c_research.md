# Research: sources/bpf-next/drivers/mmc/host/moxart-mmc.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/moxart-mmc.c`
- Purpose: standalone platform MMC host driver for Moxa ART / Faraday FTSDC010-style hardware, implementing synchronous request execution with optional DMA and interrupt-driven PIO.
- Important symbols/configuration: private register map (`REG_*`) and bitfields (`CMD_*`, `DCR_*`, `MASK_*`). `struct moxart_host` stores current SG position, DMA channels, completions, FIFO width, timeout, and transfer bookkeeping.
- Core flow: `moxart_request()` prepares data, sends command synchronously via `moxart_send_command()`, then either performs a blocking DMA transfer (`moxart_transfer_dma()`) or waits for PIO completion signaled by IRQ-driven `moxart_transfer_pio()`. It finishes by waiting for data status and optional stop command.
- Dependencies: platform device + OF resource/IRQ parsing, MMC core, DMA engine with `"tx"`/`"rx"` channels, clk rate as input clock, and SG virtual access for PIO. No runtime PM or advanced async MMC pre_req/post_req integration is present.
- Integration role: simple host implementation compared with MMCI/MediaTek drivers; it exposes only `.request`, `.set_ios`, and `.get_ro`.
- Risks: request handling is largely synchronous and waits on completions with long timeouts, so latency and recovery are simpler but less scalable. DMA path maps the entire SG each transfer without reusable prep. `moxart_send_command()` treats response CRC failure as `-EIO` and data CRC failure as timeout-style handling later, so error classification is coarse.
- Study notes: understand `moxart_wait_for_status()` first; much of the driver uses polling loops around status bits even though data PIO entry itself is IRQ-triggered.
