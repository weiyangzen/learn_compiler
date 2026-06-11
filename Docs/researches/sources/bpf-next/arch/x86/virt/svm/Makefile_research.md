# Research: sources/bpf-next/arch/x86/virt/svm/Makefile

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/svm/Makefile`
Purpose: selects AMD SVM/SEV sources based on config. Integration role: build hook for SNP/SEV support and command-line parsing. Risks/study notes: split between `CONFIG_KVM_AMD_SEV` and `CONFIG_CPU_SUP_AMD`.
