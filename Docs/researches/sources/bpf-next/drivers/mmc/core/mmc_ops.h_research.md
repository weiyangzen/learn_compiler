# Research: sources/bpf-next/drivers/mmc/core/mmc_ops.h

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/mmc_ops.h`
- Purpose: shared declarations for MMC command helpers plus the inline bitfield extractor used when decoding CSD/CID responses.
- Important symbols/configuration: `enum mmc_busy_cmd` classifies busy-state polling context; prototypes expose selection, switch, status, EXT_CSD, tuning, BKOPS, sanitize, and CMDQ helpers; `unstuff_bits()` extracts packed response fields from 128-bit register words.
- Dependencies: consumed by `mmc.c`, `mmc_ops.c`, `mmc_test.c`, and likely other core files through `struct mmc_host/card/command`.
- Integration role: narrow interface boundary between MMC policy code and transport helpers.
- Risks: `unstuff_bits()` is bit-layout sensitive and assumes the response word ordering used by the core; misuse of `enum mmc_busy_cmd` would change polling/error semantics.
- Study notes: treat `unstuff_bits()` as foundational for register decoding in `mmc.c`.
