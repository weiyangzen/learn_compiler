# Research: sources/bpf-next/drivers/hwmon/occ/sysfs.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/sysfs.c`
- Purpose: auxiliary sysfs control/status layer for OCC-global state outside per-sensor dynamic attributes.
- Important symbols: exposes files like `occ_master`, `occ_active`, `occ_state`, `occs_present`, `occ_mode`, throttling flags, and `occ_error`; `occ_sysfs_poll_done()` compares current and previous OCC header bits and emits `sysfs_notify()` on state changes.
- Configuration/dependencies: consumes the poll-response header fields parsed in `common.c`; `occ_active_store()` toggles OCC activation through `occ_active()`.
- Integration role: complements the dynamic hwmon sensor files with OCC management/status metadata and asynchronous notification support for readers polling sysfs.
- Risks: only some state changes generate notifications; `occ_state` is intentionally not notified even though it may matter operationally; inactive-state reads return `0` for `occ_active` but `-ENODATA`-encoded text values for most other fields.
- Study notes: this file is the “control plane” around the sensor plane from `common.c`; the previous-value cache fields in `struct occ` exist mainly for this notification logic.
