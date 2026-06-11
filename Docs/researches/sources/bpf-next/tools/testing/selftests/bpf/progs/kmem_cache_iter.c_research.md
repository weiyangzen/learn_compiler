# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kmem_cache_iter.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kmem_cache_iter.c`
Purpose: positive iterator coverage for `iter/kmem_cache` and `bpf_for_each(kmem_cache, ...)`. It seq-prints cache name/size, stores snapshots in `slab_result`, caches a `task_struct` slab entry in `slab_hash`, then later validates `bpf_get_kmem_cache(bpf_get_current_task())` and compares open-coded iteration ordering with the seq iterator output. Risks: fixed result-array sizing and dependence on stable slab names like `"task_struct"`.
