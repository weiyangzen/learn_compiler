# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_asm.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_asm.h`
Assembly/C boundary definitions for Book3S KVM handlers. In asm mode, `DO_KVM` expands exception trampolines only for handled vectors under `CONFIG_KVM_BOOK3S_HANDLER`; in C mode it defines `struct kvm_split_mode`, `struct kvmppc_host_state`, and `struct kvmppc_book3s_shadow_vcpu` used in PACA and shadow-state handling. Integration role is to keep real-mode exception code and host/guest save areas synchronized. Risk/study note: field layout here is consumed by assembly, so structure changes require matching offset updates elsewhere.
