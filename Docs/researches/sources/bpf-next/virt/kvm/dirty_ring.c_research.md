# Research: sources/bpf-next/virt/kvm/dirty_ring.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/virt/kvm/dirty_ring.c`
Core implementation of KVM dirty-ring tracking. Important logic includes ring allocation/free, used/full/soft-full checks, `kvm_dirty_ring_push()`, `kvm_dirty_ring_reset()` batching GFNs by slot/mask for MMU updates, and `kvm_dirty_ring_check_request()` forcing `KVM_EXIT_DIRTY_RING_FULL`. Risks are subtle ordering/concurrency rules and the implicit power-of-two indexing pattern via `& (ring->size - 1)`.
