# Research: sources/bpf-next/drivers/rtc/rtc-bq4802.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-bq4802.c`
- Purpose: TI BQ4802 RTC driver for platform devices, supporting either I/O-port or MMIO register access through function pointers.
- Important symbols/config: `struct bq4802` stores backend-specific `read`/`write` callbacks; `bq4802_read_time()`/`bq4802_set_time()` freeze updates via register `0x0e`, read century from `0x0f`, and convert BCD fields.
- Dependencies/integration/risk notes: integrates with platform resource discovery and `devm_rtc_device_register`; locking is local `spinlock_t` around register access; no alarm support, no explicit range limits, and manual register offsets are magic-numbered rather than named.
