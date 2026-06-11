# Research: sources/bpf-next/drivers/s390/char/sclp_ap.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_ap.c`
- Purpose: thin wrappers for AP adapter configure/deconfigure SCLP commands.
- Important symbols: private SCCB `struct ap_cfg_sccb`, `do_ap_configure()`, exported `sclp_ap_configure()` / `sclp_ap_deconfigure()`.
- Dependencies/integration: depends on `SCLP_HAS_AP_RECONFIG` facility bit and `sclp_sync_request()` from `sclp_cmd.c`.
- Risks/study notes: only accepts a handful of response codes as success; command encodes `apid` in bits 8..15 and allocates a DMA page per request.
