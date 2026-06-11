# Research: sources/bpf-next/drivers/ufs/core/ufs-debugfs.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-debugfs.h`
- Purpose: public debugfs hook declarations for the UFS core.
- Important symbols/config: real prototypes under `CONFIG_DEBUG_FS`, stubbed no-op inlines otherwise.
- Dependencies: only forward-declares `struct ufs_hba`; includes `linux/init.h` and `linux/types.h`.
- Integration role: lets core code call debugfs setup/teardown unconditionally while compiling away feature cost when debugfs is disabled.
- Risks/study notes: no-op stubs mean callers must not rely on side effects when `CONFIG_DEBUG_FS=n`.
