# Research: sources/bpf-next/drivers/mmc/host/renesas_sdhi.h

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi.h`
- Purpose: shared internal header for Renesas SDHI host variants, defining platform description, quirks, DMA-private state, SCC tuning data, and exported probe/PM helpers.
- Important symbols/configuration: `struct renesas_sdhi_of_data` describes per-compatible flags/caps/bus width/SCC offsets/segment limits; `struct renesas_sdhi_quirks` captures HS400, DMA, and tuning quirks; `struct renesas_sdhi` is the private runtime object layered on top of `tmio_mmc`.
- Dependencies/integration: tightly coupled to `tmio_mmc_host`/`tmio_mmc_data`, DMAEngine, reset control, pinctrl, regulator framework, and the two concrete DMA backends.
- Risks: many behaviors are selected by quirk flags and `of_data`; understanding a specific SoC requires resolving both. The header also establishes shared state (`needs_adjust_hs400`, tap bitmaps, `card_is_sdio`) that later code mutates across tuning and IRQ paths.
- Study notes: start here before reading the Renesas source files; it explains the abstraction boundary between common SDHI logic and backend-specific DMA drivers.
