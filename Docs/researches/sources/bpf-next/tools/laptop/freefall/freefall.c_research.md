# Research: sources/bpf-next/tools/laptop/freefall/freefall.c

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/laptop/freefall/freefall.c`
- Purpose: daemon that listens on `/dev/freefall` and parks disk heads / toggles LED during free-fall events on supported laptops.
- Important symbols: `set_unload_heads_path()`, `valid_disk()`, `write_int()`, `set_led()`, `protect()`, `ignore_me()` SIGALRM handler, daemonized main loop reading event counts.
- Dependencies: sysfs `/sys/block/.../device/unload_heads`, optional LED path `/sys/class/leds/hp::hddprotect/brightness`, `/dev/freefall`, realtime scheduling APIs, syslog.
- Integration role: userspace companion to kernel freefall sensor support and HDD protection hooks.
- Risks: uses `strncpy` without explicit terminator for `device_path`; `signal` handlers call non-async-signal-safe functions (`protect`, `set_led`); `if (1 || on_ac() || lid_open())` hardwires the short alarm path; assumes legacy HDD unload-heads sysfs ABI.
- Study notes: this is policy-heavy userspace, not generic library code; the stubbed `on_ac()`/`lid_open()` indicate incomplete hardware-policy logic.
