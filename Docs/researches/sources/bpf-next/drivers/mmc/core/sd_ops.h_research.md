# Research: sources/bpf-next/drivers/mmc/core/sd_ops.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sd_ops.h`
Purpose: declarations for the SD command helper layer. Important symbols: prototypes for bus-width, OCR, IF_COND, RCA, SCR/SSR, APP_CMD, extension-address, and `mmc_uhs2_prepare_cmd()`. Dependencies: only forward declarations and `linux/types.h`. Integration role: shared contract between classic SD, SDIO-combo, and UHS-II transport code. Risks: the header exposes UHS-II preparation despite living in `sd_ops`, so naming is broader than plain “SD ops”. Study notes: `mmc_uhs2_prepare_cmd()` is implemented in `sd_uhs2.c`, not here.
