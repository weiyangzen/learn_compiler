# Research: sources/bcc/libbpf-tools/slabratetop.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/slabratetop.bpf.c`
eBPF collector for slab allocation rates, attached to `kmem_cache_alloc` or `kmem_cache_alloc_noprof`. It keys `slab_entries` by the kernel `name` pointer and stores a copied cache name plus running `count` and `size`; `target_pid` is the only runtime filter. Main risk is concurrency: `valuep->count++` and `valuep->size += ...` are non-atomic updates to shared hash-map values, so heavily contended caches can lose increments.
