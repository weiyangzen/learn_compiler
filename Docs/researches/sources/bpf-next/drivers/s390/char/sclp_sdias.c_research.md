# Research: sources/bpf-next/drivers/s390/char/sclp_sdias.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_sdias.c`
- Purpose: SCLP “store data in absolute storage” support, primarily for dump/HSA retrieval.
- Important symbols: global DMA SCCB `sclp_sdias_sccb`, completions `evbuf_accepted`/`evbuf_done`, `sdias_sclp_send()`, exported `sclp_sdias_blk_count()` / `sclp_sdias_copy()`, and sync/async init probes.
- Dependencies/integration: uses `sclp_register()` with either send-only or send+receive mode depending on platform behavior, and checks dump-IPL state via `is_ipl_type_dump()`.
- Risks: retries are manual (`SDIAS_RETRIES` * 500ms); sync vs async mode selection is runtime-detected; code is globally serialized by `sdias_mutex` and backed by a single shared SCCB.
- Study notes: event id is hard-coded to `4712`; copy requests pass absolute destination addresses and 4K block counts to firmware.
