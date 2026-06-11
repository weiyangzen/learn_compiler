# Research: sources/bpf-next/drivers/greybus/debugfs.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/debugfs.c`
- Purpose: owns the Greybus debugfs root directory.
- Important symbols/config: `gb_debug_root`, `gb_debugfs_init()`, `gb_debugfs_cleanup()`, `gb_debugfs_get()`.
- Dependencies: `debugfs_create_dir()`, `debugfs_remove_recursive()`.
- Integration role: shared anchor used by other files (`es2.c`, `svc.c`) to publish transport/SVC diagnostics.
- Risks: no error handling if debugfs creation fails; callers must tolerate `gb_debugfs_get()` returning `NULL`.
- Study notes: intentionally tiny wrapper; lifetime is global to Greybus core init/exit.
