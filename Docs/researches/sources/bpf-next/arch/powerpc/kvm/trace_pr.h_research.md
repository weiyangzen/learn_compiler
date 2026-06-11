# Research: sources/bpf-next/arch/powerpc/kvm/trace_pr.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/trace_pr.h`
Book3S PR tracepoints covering reentry, MMU map/invalidate/flush activity, SLB operations, and exit reasons. Key events are `kvm_book3s_reenter`, `kvm_book3s_64_mmu_map`, `kvm_book3s_mmu_map`, `kvm_book3s_mmu_invalidate`, `kvm_book3s_mmu_flush`, `kvm_book3s_slb_*`, and `kvm_exit`. Integration is primarily with PR MMU state transitions; because this header mixes 32/64-bit and Book3S-only concerns, config guards matter when searching for trace consumers.
