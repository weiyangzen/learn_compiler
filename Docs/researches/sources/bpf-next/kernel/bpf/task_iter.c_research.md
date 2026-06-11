# Research: sources/bpf-next/kernel/bpf/task_iter.c

Source group: `group-003906-cddbd45d4567`
Grouped report: `Docs/researches/groups/group-003906-cddbd45d4567_research.md`

## `sources/bpf-next/kernel/bpf/task_iter.c`
- Purpose: implements BPF iterator targets over tasks, task files, and task VMAs, plus iterator kfuncs for walking task VMAs, cgroup CSS tasks, and generic task/thread iteration.
- Important symbols/configuration: seq iterator private structs `bpf_iter_seq_task_*`; target registrations `task_reg_info`, `task_file_reg_info`, `task_vma_reg_info`; attach parser `bpf_iter_attach_task()`; exported kfunc families `bpf_iter_task_vma_*`, `bpf_iter_css_task_*`, `bpf_iter_task_*`; `CONFIG_CGROUPS`, `CONFIG_MMU`, `CONFIG_PER_VMA_LOCK` gates.
- Iterator implementation: classic seq_file start/next/stop/show callbacks feed BPF programs through `bpf_iter_run_prog()`. Task and task_file iterators hold task/file refs carefully across records. Task VMA iteration is more complex: it tracks `prev_vm_*`, handles `mmap_lock` contention by unlocking/relocking, and re-finds the next VMA to preserve forward progress across userspace reads.
- Dependencies/integration: relies on pid namespaces, task and file refcount helpers, mmap locking, BTF tracing IDs, `bpf_iter_reg_target()`, global BPF memory allocator, and async mmap unlock work from `mmap_unlock_work.h`.
- Kfunc role: `bpf_find_vma()` gives callback-based point lookup under trylock semantics; `bpf_iter_task_vma_*` provides a safer stateful VMA iterator for BPF programs using per-VMA locking/RCU patterns; CSS/task iterators expose kernel iteration primitives directly to BPF.
- Risks: lifetime/locking is the hard part. VMA iteration mixes RCU lookup, per-VMA locking, copied snapshots, async `mmput`, and lock contention fallback; subtle bugs here would be use-after-free or starvation. The comments document intended recovery paths and are worth treating as part of the design.
- Study notes: separate two concepts: seq_file-based iterator targets exposed through `bpf_iter` links, and standalone kfunc iterators usable from BPF programs. The VMA path is the richest example of how BPF-facing iteration is made safe over mutable MM state.
