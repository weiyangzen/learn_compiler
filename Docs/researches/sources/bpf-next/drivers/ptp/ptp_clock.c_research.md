# Research: sources/bpf-next/drivers/ptp/ptp_clock.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_clock.c`
Purpose: core PTP clock class/registration layer, shared event fanout, POSIX clock operations, PPS integration, and module init/exit.

Important symbols/configuration: `ptp_class`, `ptp_clocks_map`, `ptp_clock_register()/unregister()`, `ptp_clock_event()`, and `ptp_clock_ops`; queue helpers manage timestamp ring buffers; worker support is built around `do_aux_work`.

Dependencies: depends on `ptp_private.h`, debugfs, xarray, posix clocks, PPS, and generic device/class infrastructure.

Integration role: all PHC drivers plug in here by providing `struct ptp_clock_info`; this file creates the device node/class instance, default queue, optional auxiliary kworker, debugfs hooks, and event distribution to per-open queues.

Risks: registration has a long unwind path; errors in driver callbacks can leak complexity into userspace behavior; `ptp_clock_release()` assumes an initial queue exists and removes the first list entry unconditionally; free-running clock rejection in `adjtime/settime` depends on `ptp_clock_freerun()` state external to this file.

Study notes: `ptp_clock_register()` is the main lifecycle function. `ptp_clock_event()` plus `ptp_chardev.c` explains how hardware interrupts become readable extts/PPS events.
