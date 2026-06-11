# Research: sources/bpf-next/drivers/hwtracing/stm/heartbeat.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/heartbeat.c`
- Periodic test/source driver that emits a fixed heartbeat string over STM using hrtimers.
- Important symbols/config: module params `nr_devs`, `interval_ms`; per-device `active` flag; link/unlink start and cancel timers.
- Integration role: simple traffic generator for STM transports and policies.
- Risks/study notes: one channel per source; timer restarts depend on `active`, so unlink is the stop control.
