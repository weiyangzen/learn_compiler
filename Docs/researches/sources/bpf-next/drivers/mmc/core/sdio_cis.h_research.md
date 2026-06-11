# Research: sources/bpf-next/drivers/mmc/core/sdio_cis.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_cis.h`
Purpose: declarations for common/function CIS read/free helpers. Important symbols: `sdio_read_common_cis()`, `sdio_free_common_cis()`, `sdio_read_func_cis()`, `sdio_free_func_cis()`. Dependencies: none beyond forward declarations. Integration role: imported by `sdio.c` and `sdio_bus.c` for metadata loading and cleanup. Risks: none visible beyond ownership assumptions encoded in `.c`. Study notes: function and common CIS storage are intentionally separate APIs because their lifetime rules differ.
