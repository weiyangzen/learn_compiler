# Research: sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.h

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.h`
- Purpose: minimal host-shadow MMU interface for the rest of e500 KVM.
- Important symbols/config: exports `inval_gtlbe_on_host()`, `e500_mmu_host_init()`, and `e500_mmu_host_uninit()`.
- Dependencies: only meaningful with `struct kvmppc_vcpu_e500` from `e500.h`.
- Integration role: keeps host shadow implementation details separated from guest MMU emulation.
- Risks: thin header, but the API shape shows that invalidation and init/uninit are lifecycle-critical across files.
- Study notes: use this as the boundary when tracing guest-side versus host-shadow-side MMU code.
