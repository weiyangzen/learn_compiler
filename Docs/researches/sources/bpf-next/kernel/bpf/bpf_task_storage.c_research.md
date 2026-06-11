# Research: sources/bpf-next/kernel/bpf/bpf_task_storage.c

Source group: `group-003899-0c333a2e6bfa`
Grouped report: `Docs/researches/groups/group-003899-0c333a2e6bfa_research.md`

## `sources/bpf-next/kernel/bpf/bpf_task_storage.c`
- Purpose: implements task-local BPF storage map operations and helper functions for attaching arbitrary map values to `task_struct` instances.
- Important symbols/configuration: `DEFINE_BPF_STORAGE_CACHE(task_cache)` supplies cache backing; `task_storage_ptr()` identifies `task->bpf_storage` as the owner slot; `bpf_pid_task_storage_lookup_elem()`, `..._update_elem()`, and `..._delete_elem()` expose pidfd-keyed syscalls; helpers `bpf_task_storage_get` and `bpf_task_storage_delete` are the in-kernel BPF helper entry points.
- Dependencies: depends on generic `bpf_local_storage` infrastructure, pidfd-to-`struct pid` translation, RCU protection, task lifetime/refcounting, and BTF tracing IDs for `task_struct` helper argument typing.
- Integration role: this is the task-specific adapter layer over generic local storage. It plugs task ownership into common storage code and defines the user/kernel helper APIs used by BPF programs and syscalls.
- Risks: syscalls assume callers are already under RCU read-side protection when resolving pid-to-task; `bpf_task_storage_get()` only creates storage if the task is still refcounted, so races with task teardown can yield NULL even with create flags; `BPF_F_LOCK` is rejected when the map’s BTF record contains `BPF_UPTR`.
- Study notes: the public map interface is pidfd-keyed, but in-program helpers operate directly on `struct task_struct *`. Deletion is centralized through `task_storage_delete()` plus `bpf_selem_unlink()`, emphasizing that ownership and unlink semantics live in generic local-storage code rather than here.
