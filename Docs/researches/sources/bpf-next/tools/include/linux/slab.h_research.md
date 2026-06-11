# Research: sources/bpf-next/tools/include/linux/slab.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/slab.h`
Purpose: userspace slab/kmalloc API surface for tools, including cache metadata and sheaf batching interfaces.

Important symbols/configuration: `kmalloc/kfree/kmalloc_array`, `kzalloc`, `struct kmem_cache`, `struct kmem_cache_args`, `kmem_cache_create` `_Generic` wrapper, bulk/sheaf helpers, slab flags (`SLAB_HWCACHE_ALIGN`, `SLAB_TYPESAFE_BY_RCU`, etc.). `kzalloc_node` aliases to `kmalloc`.

Dependencies/integration: depends on `linux/types.h`, `linux/gfp.h`, `pthread.h`; integrates kernel-style allocators with a userspace backing implementation elsewhere.

Risks/study notes: ABI of `struct kmem_cache` is local to tools implementation, not kernel ABI. `_Generic` overloading for `kmem_cache_create` is subtle; callers pass either args pointer, `NULL`, or legacy align/flags/ctor signature.
