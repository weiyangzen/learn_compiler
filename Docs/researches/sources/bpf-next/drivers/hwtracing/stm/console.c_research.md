# Research: sources/bpf-next/drivers/hwtracing/stm/console.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/console.c`
- Simple STM source that mirrors kernel console output to an STM link.
- Important symbols: static `stm_console` source device; link/unlink handlers register/unregister a `struct console`; `stm_console_write()` forwards to `stm_source_write()`.
- Dependencies/integration: depends on generic STM source registration and requires userspace/admin to link the source to an STM device via sysfs.
- Risks/study notes: source has exactly one channel and writes raw console bytes without extra framing beyond whatever STM protocol is active downstream.
