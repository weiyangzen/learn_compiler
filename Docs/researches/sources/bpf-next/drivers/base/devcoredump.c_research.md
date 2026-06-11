# Research: sources/bpf-next/drivers/base/devcoredump.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/devcoredump.c`
- Purpose: generic device coredump framework exposing crash data via `/sys/class/devcoredump`.
- Important symbols: `struct devcd_entry`, `dev_coredumpv()`, `dev_coredumpm_timeout()`, `dev_coredumpsg()`, `dev_coredump_put()`, and the class-wide `disabled` attribute.
- Data model: each dump is a device in `devcd_class` with a binary `data` attribute and delayed self-destruction via `del_wk`.
- Dependencies: driver core class/device APIs, delayed work, scatterlist helpers, module refcounting, sysfs link creation, and caller-provided `read`/`free` callbacks.
- Integration role: lets subsystems publish opaque crash blobs without inventing their own file lifetime and userspace ABI; links each dump device back to the failing device with sysfs symlinks.
- Risks / study notes: most complexity is race handling between device creation, timeout expiry, manual deletion, and global disabling; `devcd_disabled` is intentionally write-once as a lockdown mechanism; if a dump already exists for a failing device, new dumps are discarded rather than replacing it.
