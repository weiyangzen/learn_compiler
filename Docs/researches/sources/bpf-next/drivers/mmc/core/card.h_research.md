# Research: sources/bpf-next/drivers/mmc/core/card.h

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/card.h`
- Purpose: private card-layer helpers: state-bit macros, fixup definitions, vendor IDs, and quirk accessors.
- Important symbols: state flags like `MMC_STATE_PRESENT` and helpers such as `mmc_card_removed()`; `struct mmc_fixup` and macros like `MMC_FIXUP`, `SDIO_FIXUP`, `SDIO_FIXUP_COMPATIBLE`; many inline quirk predicates.
- Dependencies: builds on `linux/mmc/card.h`.
- Integration role: shared metadata layer used across core, bus, and block code to interpret card state and apply vendor-specific quirks/fixups.
- Risks/study notes: fixup matching is intentionally broad and can alter behavior globally for matched cards; the many inline quirk checks are worth recognizing when reading request/error paths elsewhere.
