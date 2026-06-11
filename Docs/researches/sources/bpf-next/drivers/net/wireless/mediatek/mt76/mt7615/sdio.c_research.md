# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/sdio.c`
- Purpose: binds the MT7663 SDIO variant, defines SDIO-specific worker/interrupt parsing, and handles SDIO suspend/resume.
- Important symbols: `mt7663s_table[]` matches SDIO ID `0x7603`; `mt7663s_txrx_worker()` wraps the shared SDIO worker in connac PM ref/unref; `mt7663s_parse_intr()` reads raw interrupt status from `MCR_WHISR` into generic `mt76s_intr`.
- Probe flow: clones `mt7615_ops`, allocates an `mt76_dev`, sets `mt7663_usb_sdio_reg_map`, initializes the SDIO core via `mt76s_init()`/`mt76s_hw_init()`, allocates RX/TX queues, creates a real-time-ish TX/RX worker, and delegates registration to `mt7663_usb_sdio_register_device()`.
- Dependencies: uses `../sdio.h`, shared USB/SDIO TX paths from `usb_sdio.c`, and MCU init from `sdio_mcu.c`.
- Risks: PM and worker interactions are easy to get wrong; suspend disables several SDIO workers and clears `MT76_READING_STATS`, so resume paths depend on correct worker restoration and firmware ownership control.
- Study notes: this transport reuses a large amount of USB/SDIO-common logic; study it alongside `usb_sdio.c` and `sdio_mcu.c`.
