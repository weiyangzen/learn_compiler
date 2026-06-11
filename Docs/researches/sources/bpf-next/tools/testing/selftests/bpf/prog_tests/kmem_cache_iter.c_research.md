# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kmem_cache_iter.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kmem_cache_iter.c`
Purpose: tests kmem-cache iterators by collecting slab cache info, verifying `task_struct` slab lookup, comparing against `/proc/slabinfo`, and exercising an open-coded iterator program. Important symbols are `struct kmem_cache_result`, `subtest_kmem_cache_iter_check_task_struct()`, `subtest_kmem_cache_iter_check_slabinfo()`, `subtest_kmem_cache_iter_open_coded()`, and `bpf_iter_create()` on `slab_info_collector`. Dependencies: `kmem_cache_iter.skel.h`, iterator link FD reading, `/proc/slabinfo`, and optional SLUB debug exposure. Risks/study notes: slabinfo comparison only checks stable fields (name, object size), which is the right boundary for a live allocator structure test.
