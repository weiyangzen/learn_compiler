# Research: sources/bpf-next/drivers/mmc/core/sdio_cis.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_cis.c`
Purpose: read and parse SDIO CIS tuples for common card metadata and per-function metadata, while preserving unknown tuples for client drivers. Important symbols: tuple parsers `cistpl_vers_1()`, `cistpl_manfid()`, `cistpl_funce_*()`, generic `cis_tpl_parse()`, `sdio_read_common_cis()`, `sdio_read_func_cis()`, and free helpers. Dependencies: CMD52 access via `mmc_io_rw_direct()`, CCCR/tuple layout constants, jiffies timeout handling, and dynamically linked `sdio_func_tuple` lists. Integration role: fills `card->cis`, `func->vendor/device/max_blksize/info`, and exports opaque vendor tuples to function drivers. Risks: parser tolerates unknown tuples by queueing them, but malformed tuples can still abort reads; `cistpl_vers_1()` copies strings from raw tuple data and assumes standard null termination layout. Study notes: function CIS tuple lists are chained onto the common CIS list tail, so freeing rules differ for card vs function.
