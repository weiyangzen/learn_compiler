# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_booke_hv_asm.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_booke_hv_asm.h`
Assembly-only BookE HV exception redirection macro header. `DO_KVM` checks guest-state via feature-fixup machinery and branches to `kvmppc_handler_<intno>_<srr1>` when `CONFIG_KVM_BOOKE_HV` and CPU HV support are present. Integration role is early exception interception for guest context on embedded HV-capable cores. Risk/study note: it assumes very specific register/save-state conventions documented in comments; handler ABI mismatches here are catastrophic.
