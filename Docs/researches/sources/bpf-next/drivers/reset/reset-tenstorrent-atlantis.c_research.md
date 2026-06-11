# Research: sources/bpf-next/drivers/reset/reset-tenstorrent-atlantis.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-tenstorrent-atlantis.c`
- Purpose: Tenstorrent Atlantis PRCM reset controller exposed as an auxiliary driver for a regmap-owning parent device.
- Key symbols: `atlantis_reset_data` describes `(reg, bit, active_low)` per reset ID; `atlantis_rcpu_resets[]` currently models only the RCPU domain; `atlantis_reset_update()` applies active-low logic through `regmap_update_bits()`.
- Dependencies/integration: auxiliary match name `"atlantis_prcm.rcpu-reset"` passes `driver_data` pointer to reset table; regmap comes from parent with `dev_get_regmap()`.
- Risks/study notes: only assert/deassert ops exist, no status/reset; array is designated by DT binding reset enums and includes trailing holes if enum space is sparse, so `count = ARRAY_SIZE()` must match binding expectations exactly.
