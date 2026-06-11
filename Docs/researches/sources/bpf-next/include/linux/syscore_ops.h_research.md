# Research: sources/bpf-next/include/linux/syscore_ops.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/syscore_ops.h`
- Purpose: API for registering “syscore” callbacks that run during very late suspend/resume/shutdown phases for core system components.
- Important symbols/config: `syscore_ops`, `syscore`, `register_syscore()`, `unregister_syscore()`, and global phase runners `syscore_suspend/resume/shutdown()`.
- Dependencies/integration: depends on list handling; used by low-level subsystems needing sequencing outside regular device PM.
- Risks/study notes: these hooks run in sensitive global phases, so ordering and allowed operations matter even though not described here. Only suspend/resume are config-gated by `CONFIG_PM_SLEEP`; shutdown remains globally available.
