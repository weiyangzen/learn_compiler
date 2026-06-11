# Research: sources/bpf-next/include/linux/sync_core.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/sync_core.h`
- Purpose: architecture abstraction for “sync core” operations needed before returning to userspace or during MM switches.
- Important symbols/config: `sync_core_before_usermode()` and `prepare_sync_core_cmd(struct mm_struct *mm)`; both are real arch hooks when corresponding configs are set, otherwise dummy no-ops.
- Dependencies/integration: optionally includes `asm/sync_core.h`; callers can use these helpers without scattering arch ifdefs.
- Risks/study notes: no-op fallbacks encode an assumption that some architectures are already core-serializing in their return/switch paths. Studying actual security or ordering guarantees requires the arch implementation, not this header alone.
