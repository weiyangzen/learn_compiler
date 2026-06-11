# Research: sources/bpf-next/arch/riscv/kvm/tlb.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/tlb.c`
- Purpose: local and remote TLB/HFENCE machinery for G-stage and VS-stage invalidations, with optional SvINVAL and NACL acceleration paths.
- Important symbols: `has_svinval()` gates HINVAL vs HFENCE instruction sequences; `make_xfence_request()` is the fan-out helper for per-VCPU request delivery with optional queued fence metadata.
- Local fence helpers: `kvm_riscv_local_hfence_gvma_*` and `kvm_riscv_local_hfence_vvma_*` issue page-range or full invalidations, temporarily swapping `HGATP` for VS-stage cases.
- Request queueing: `vcpu_hfence_enqueue/dequeue()` manage a fixed-size per-VCPU queue in `vcpu->arch`; if enqueue fails, request escalation falls back to broader flush requests.
- Runtime integration: `kvm_riscv_local_tlb_sanitize()` flushes stale VMID-tagged entries when a VCPU migrates CPUs; process helpers apply queued requests using NACL or direct instructions.
- Dependencies: KVM request bits, VMID helpers, per-VCPU PMU accounting for fence events, and static key `kvm_riscv_vsstage_tlb_no_gpa`.
- Risks/study notes: queue overflow intentionally widens the flush scope; range-based invalidation falls back to full flush when the range would exceed one page-table’s worth of entries.
