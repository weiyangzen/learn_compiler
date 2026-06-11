# Research: sources/bpf-next/drivers/s390/char/sclp_ctl.c

Source group: `group-003154-9e6fb17a10b8`
Grouped report: `Docs/researches/groups/group-003154-9e6fb17a10b8_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_ctl.c`
- Purpose: misc ioctl interface exposing a restricted set of raw SCLP SCCB commands to user space.
- Important symbols: whitelist `sclp_ctl_sccb_wlist`, `sclp_ctl_ioctl_sccb()`, `SCLP_CTL_SCCB` dispatch in `sclp_ctl_ioctl()`, builtin misc device `sclp`.
- Dependencies/integration: uses `asm/sclp_ctl.h` user ABI, copies a PAGE_SIZE SCCB image from user space, executes it through `sclp_sync_request()`, and copies back the response.
- Risks: only two command words are allowed; SCCB length must be present in the copied prefix and at least 8 bytes; user pointer is carried as `u64` and cast back with `u64_to_uptr()`.
- Study notes: the interface is synchronous and page-bounded, not a generic arbitrary-length SCCB transport.
