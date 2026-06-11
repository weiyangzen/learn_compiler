# Research: sources/bpf-next/drivers/mmc/core/Kconfig

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/Kconfig`
- Purpose: Kconfig for MMC core features, block driver, test/debug options, power-sequencing helpers, and inline crypto.
- Important symbols/configuration: `PWRSEQ_*` tristates, `MMC_BLOCK`, `MMC_BLOCK_MINORS`, `SDIO_UART`, `MMC_TEST`, and `MMC_CRYPTO`.
- Dependencies: several options depend on `OF`, `BLOCK`, `TTY`, `BLK_INLINE_ENCRYPTION`, or specific WLAN/BT SDIO drivers.
- Integration role: controls which optional source files from `core/Makefile` are built and which runtime features appear in the block/core code.
- Risks/study notes: `MMC_BLOCK` defaults to `y` and effectively defines the user-visible storage path; `MMC_CRYPTO` is compile-time gated and later becomes stubbed no-ops when disabled.
