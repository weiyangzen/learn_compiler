# Research: sources/bpf-next/drivers/s390/char/sclp_cmd.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_cmd.c`
- Purpose: synchronous command helpers layered on top of the SCLP queue for CPU/core, channel-path, and related information/configuration operations.
- Important symbols: `sclp_sync_request_timeout()`, completion callback, `_sclp_get_core_info()`, `sclp_core_configure()/deconfigure()`, `sclp_chp_configure()/deconfigure()/read_info()`.
- Dependencies/integration: relies on `sclp_add_request()` core queueing and facility macros such as `SCLP_HAS_CPU_INFO`, `SCLP_HAS_CPU_RECONFIG`, `SCLP_HAS_CHP_INFO`.
- Risks: sync requests allocate transient `struct sclp_req` objects and wait uninterruptibly on completion; response-code validation is per-command and converts unexpected codes to `-EIO`.
- Study notes: `_sclp_get_core_info()` chooses extended SCCB size when facility 140 is present, then uses `sclp_fill_core_info()` from `sclp.h`.
