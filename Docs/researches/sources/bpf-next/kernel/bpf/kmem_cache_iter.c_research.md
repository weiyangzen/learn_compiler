# Research: sources/bpf-next/kernel/bpf/kmem_cache_iter.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/kmem_cache_iter.c`

Purpose: defines a BPF iterator target over global `kmem_cache` objects and exposes matching iterator kfuncs for programmatic traversal.

Important symbols/configuration:
- Open-coded iterator state is `struct bpf_iter_kmem_cache` / `struct bpf_iter_kmem_cache_kern`.
- Kfunc lifecycle: `bpf_iter_kmem_cache_new()`, `bpf_iter_kmem_cache_next()`, `bpf_iter_kmem_cache_destroy()`.
- Seq integration uses `kmem_cache_iter_seq_*` and `struct bpf_iter__kmem_cache` as the runtime context passed to iterator BPF programs.
- Registration is via `bpf_kmem_cache_reg_info` and `late_initcall(bpf_kmem_cache_iter_init)`; the context argument is typed with `bpf_kmem_cache_btf_id`.

Dependencies:
- Internal slab allocator structures from `../../mm/slab.h`, especially `slab_caches` and `slab_mutex`.
- Generic BPF iterator runtime: `bpf_iter_get_info()`, `bpf_iter_run_prog()`, target registration helpers.

Integration role:
- Bridges slab-cache enumeration into the generic BPF iterator framework and seq_file plumbing.
- Refcount manipulation keeps the current cache alive across unlock/relock boundaries, while boot caches with negative refcounts are explicitly excluded from refcount changes.

Risks:
- Iterator correctness depends on ad hoc slab refcount handling under `slab_mutex`; mistakes could leak or prematurely destroy caches.
- The seq path can miss entries if caches are deleted between rescans; the comment explicitly accepts this race as rare.
- This file depends on slab internals, so allocator refactoring could break assumptions.

Study notes:
- Compare the kfunc iterator API with the seq_file iterator path; both walk the same list but are used in different execution models.
- Pay attention to the destroy path: dropping the last ref may call `kmem_cache_destroy()` outside the mutex.
