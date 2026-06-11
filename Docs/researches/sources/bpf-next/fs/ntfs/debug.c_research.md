# Research: sources/bpf-next/fs/ntfs/debug.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/debug.c`
- Purpose: logging and debug dump support for the NTFS driver.
- Important symbols/configuration: `__ntfs_warning()` and `__ntfs_error()` prepend function/device context and use ratelimited logging unless `DEBUG` is enabled; `__ntfs_error()` additionally calls `ntfs_handle_error(sb)`. Under `DEBUG`, `debug_msgs` gates `__ntfs_debug()` and `ntfs_debug_dump_runlist()`.
- Dependencies: kernel printk/va_format infrastructure and `runlist.h` for debug dumping.
- Integration role: common diagnostics layer used throughout the NTFS code; error logging doubles as an error-handling hook trigger.
- Risks: because `__ntfs_error()` invokes `ntfs_handle_error()`, logging an error is not purely observational; it may have filesystem-state consequences. Debug dump helpers assume caller-supplied synchronization.
- Study notes: when following control flow, distinguish `ntfs_debug()` noise from `ntfs_error()` sites, since the latter can escalate mount/volume error handling.
