# Research: sources/bpf-next/fs/smb/server/misc.h

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/misc.h`
- Purpose: public declarations for the helpers in `misc.c`, plus procfs helper declarations when `CONFIG_PROC_FS` is enabled.
- Important symbols/configuration: `KSMBD_DIR_INFO_ALIGNMENT`, `NTFS_TIME_OFFSET`, and the `ksmbd_const_name` proc-display helper type. The header also provides no-op inline proc helpers when procfs is disabled.
- Dependencies: forward declarations keep compile-time coupling light; `unicode_map`, `path`, `timespec64`, and procfs types are consumed by many server modules.
- Integration role: this is a shared utility surface for pathname conversion, time conversion, and optional proc reporting.
- Risks: the proc API is conditionally compiled, so users must not assume proc objects exist at runtime. `NTFS_TIME_OFFSET` is ABI-sensitive; changing it would break timestamp conversion semantics.
- Study notes: this header is a good map of “generic server helper” functionality; pair each declaration with its main caller to see how broadly these helpers are reused.
