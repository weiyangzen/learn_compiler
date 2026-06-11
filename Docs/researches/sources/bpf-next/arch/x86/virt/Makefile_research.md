# Research: sources/bpf-next/arch/x86/virt/Makefile

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/Makefile`
Purpose: selects virtualization support subdirectories and optional `hw.o` when KVM x86 is enabled. Integration role: build entrypoint for common VMX/SVM host-side virtualization management. Risks/study notes: KVM config is normalized with `subst m,y`.
