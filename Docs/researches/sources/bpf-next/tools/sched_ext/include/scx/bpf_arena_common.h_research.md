# Research: sources/bpf-next/tools/sched_ext/include/scx/bpf_arena_common.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/bpf_arena_common.h`
User-space companion to the arena header: defines `arena_container_of`, neutralizes BPF-only address-space annotations/casts, exposes `PAGE_SIZE`, and stubs arena allocation/free helpers as no-ops returning `NULL`. It lets shared code compile in userspace even when real arena kfuncs only exist in BPF. Integration role is source-compatibility across user/BPF compilation units. Study note: behavior is intentionally fake in user space, so logic depending on real arena allocation must be exercised in BPF/kernel context.
