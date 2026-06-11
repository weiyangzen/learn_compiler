# Research: sources/bpf-next/drivers/s390/char/sclp_vt220.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/sclp_vt220.c`
- Purpose: VT220-style SCLP tty driver, with optional console support and a separate output path from line mode.
- Important symbols/config: per-page `struct sclp_vt220_request`, queue state (`sclp_vt220_empty`, `sclp_vt220_outqueue`, `sclp_vt220_queue_running`), delayed coalescing via `sclp_vt220_timer`, and optional console hooks under `CONFIG_SCLP_VT220_CONSOLE`; input handles session markers and optional magic SysRq via `CTRL-O`.
- Dependencies/integration/risks/study notes: integrates with SCLP send/receive registration, tty core, panic/reboot notifiers, and console registration; queue draining and retry logic are callback-driven and hand-rolled; visible risks are message dropping when `sclp_console_drop` is enabled, subtle shared init counting between tty/console paths, and a lot of state transitions guarded only by one global spinlock.
