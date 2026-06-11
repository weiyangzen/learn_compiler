# Research: sources/bpf-next/drivers/char/uv_mmtimer.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/uv_mmtimer.c`
- Purpose: SGI UV misc device `/dev/mmtimer` exposing the UV RTC counter via ioctls and optional page mapping.
- Important symbols/config: `uv_mmtimer_ioctl()` handles `MMTIMER_GETOFFSET/GETRES/GETFREQ/GETBITS/MMAPAVAIL/GETCOUNTER`; `uv_mmtimer_femtoperiod` is derived from `sn_rtc_cycles_per_second`.
- Dependencies/integration: tightly coupled to UV platform helpers (`is_uv_system()`, `uv_local_mmr_address()`, `UVH_RTC`) and miscdevice registration.
- Risks/study notes: `mmap()` is read-only and exactly one page; init returns plain `-1` on several failures instead of a more specific errno; user ABI uses `unsigned long`, so counter/frequency layout is architecture-sized.
