# Research: sources/bpf-next/include/linux/profile.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/profile.h`
Purpose: interface for old-style kernel profiling hooks and `/proc/profile` support. Key items are profiling type flags, `prof_on`, `profile_init/setup/tick/hits`, `profile_hit()`, and `create_proc_profile()`, all heavily gated by `CONFIG_PROFILING` and `CONFIG_PROC_FS`. Integration touches timer/profiler paths and procfs; visible risk is that most APIs compile to cheap stubs, so callers must not depend on side effects when profiling is disabled.
