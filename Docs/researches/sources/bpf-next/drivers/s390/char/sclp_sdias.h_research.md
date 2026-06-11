# Research: sources/bpf-next/drivers/s390/char/sclp_sdias.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_sdias.h`
- Purpose: local protocol definitions for SCLP SDIAS requests and responses.
- Important symbols: event qualifiers (`SDIAS_EQ_*`), data id and address-size constants, event-status codes, and packed structs `sdias_evbuf` / `sdias_sccb`.
- Dependencies/integration: used exclusively by `sclp_sdias.c`.
- Risks/study notes: event-status codes encode partial/no-data conditions that the `.c` file maps into success-or-`-EIO` behavior.
