# Research: sources/bpf-next/tools/virtio/linux/kernel.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/kernel.h`
Main userspace kernel shim for the virtio tools subtree. It provides page/address translation helpers, allocator wrappers (`kmalloc`, `kzalloc`, `krealloc_array`, etc.), logging macros, `likely/unlikely`, `min`, and test control globals like `__kmalloc_fake`; risks include intentionally fake semantics (`synchronize_rcu()` asserts) and a visible `kzalloc()` null-dereference hazard if `kmalloc()` fails.
