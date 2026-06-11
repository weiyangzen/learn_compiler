# Research: sources/bpf-next/arch/powerpc/kvm/book3s_pr_papr.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_pr_papr.c`
- Purpose: PR-mode implementation of selected PAPR hypercalls, especially guest HPT manipulation against the userspace-provided hash page table.
- Important symbols/config: `get_pteg_addr()`, `kvmppc_h_pr_enter/remove/bulk_remove/protect`, logical CI helpers, TCE helpers, XICS dispatcher, `kvmppc_h_pr()` main switch, `kvmppc_hcall_impl_pr()`, and the default enabled-hcall list. `CONFIG_SPAPR_TCE_IOMMU` and `CONFIG_KVM_XICS` control major subsets.
- Dependencies/integration: uses `copy_from_user/copy_to_user` directly against the guest HPT backing memory, serializes with `kvm->arch.hpt_mutex`, and invokes MMU `tlbie` after destructive HPT operations. RTAS is handled separately and intentionally not enabled by default.
- Risks: correctness relies on userspace supplying a coherent HPT and on guest hypercall arguments being sane. Bulk-remove encodes status back into GPRs per PAPR protocol; partial progress and H_FUNCTION failures are possible.
- Study notes: this is not generic hcall infrastructure; it is the PR-specific fast path for hcalls that can be satisfied inside the kernel instead of exiting to userspace.
