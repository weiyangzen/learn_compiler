# Research: sources/bpf-next/drivers/s390/char/sclp.h

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp.h`
- Purpose: shared SCLP core header defining command words, event masks, SCCB helpers, request/listener structures, feature macros, and service-call/translation helpers.
- Important symbols: `SCLP_CMDW_*`, `EVTYP_*` and `*_MASK`, `struct init_sccb`, `struct read_*_sccb`, `struct sclp_req`, `struct sclp_register`, `sclp_service_call()`, and mask getter/setter helpers.
- Dependencies/integration: included by nearly every SCLP-related driver in this subset; bridges Linux code to `asm/sclp.h`/machine helpers.
- Risks/study notes: mask encoding is generic and length-dependent; several capability macros read `sclp.facilities`, so early/core init ordering matters; `sclp_service_call()` maps condition codes and exception table results into Linux errno-style returns.
