# Research: sources/bpf-next/fs/ntfs/debug.h

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/debug.h`
- Purpose: macros and declarations for NTFS logging.
- Important symbols/configuration: `ntfs_debug()` compiles to `__ntfs_debug()` only under `DEBUG`, otherwise to a dead `no_printk()` branch; `ntfs_warning()` and `ntfs_error()` capture `__func__`; `ntfs_debug_dump_runlist()` is enabled only in debug builds; `ntfs_handle_error()` is declared for error escalation.
- Dependencies: includes `<linux/fs.h>` and `runlist.h`.
- Integration role: lightweight front door that standardizes logging call sites across the driver.
- Risks: debug behavior differs materially by build mode, so troubleshooting output and runtime side effects are configuration-sensitive.
- Study notes: this header explains why most code uses macros rather than calling the logging functions directly, and why non-`DEBUG` builds keep debug call sites type-checked without emitting logs.
