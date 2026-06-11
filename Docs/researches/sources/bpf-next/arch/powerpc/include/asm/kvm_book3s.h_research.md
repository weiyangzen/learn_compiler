# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_book3s.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s.h`
Core Book3S KVM data-model header. It defines BAT and VSID mapping structs, HPTE cache entries, virtual-core state (`struct kvmppc_vcore`), per-vCPU Book3S MMU/bookkeeping (`struct kvmppc_vcpu_book3s`), VSID flag constants, and a large set of external MMU/fault/interrupt/nested helpers. It also provides inline register accessors that synchronize with nested-v2 dirty/reload bookkeeping via `KVMPPC_GSID_*`. Risk/study note: this is an ABI-rich header shared across PR/HV/nested paths, so field layout and accessor side effects matter; use accessors instead of raw field writes when nested-v2 tracking is relevant.
