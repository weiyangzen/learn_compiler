# Research: sources/bpf-next/drivers/ptp/ptp_private.h

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_private.h`
- Purpose: private core header for the PTP subsystem, defining internal queue, clock, and virtual-clock structures plus shared helper declarations.
- Important symbols/config: queue sizing constants (`PTP_MAX_TIMESTAMPS`, `PTP_DEFAULT_MAX_VCLOCKS`, `PTP_MAX_CHANNELS`), `struct timestamp_event_queue`, internal `struct ptp_clock`, and `struct ptp_vclock`.
- Dependencies: PTP char device/sysfs/core internals, POSIX clock framework, debugfs, kthread worker support, and PPS.
- Integration role: shared contract between core source files such as `ptp_sysfs.c`, `ptp_vclock.c`, and the rest of the subsystem.
- Risks: `ptp_vclock_in_use()` returns `true` on interrupted mutex acquisition, effectively treating signal interruption as “in use”; several fields are concurrency-sensitive (`tsevqs`, `n_vclocks`, pin config), so call-site locking discipline matters.
- Study notes: `queue_cnt()` is explicitly documented as lockless-reader-safe because writers only advance `tail`; `ptp_clock_freerun()` encodes a core policy decision: without cycle support, the presence of virtual clocks forces freerun behavior.
