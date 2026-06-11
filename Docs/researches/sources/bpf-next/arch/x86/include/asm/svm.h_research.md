# Research: sources/bpf-next/arch/x86/include/asm/svm.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/svm.h`
- Major AMD SVM/SEV virtualization ABI header. Defines VMCB intercept bits, control/save-area structs, GHCB/VMSA layouts, AVIC constants, SEV feature bits, and GHCB accessor generators.
- Integration spans KVM SVM, SEV-ES/SNP, Hyper-V enlightenments, and guest-host state exchange. High-risk file: nearly everything is hardware/firmware ABI, with many packed structs, fixed offsets, build-time size assertions, and generated accessors over GHCB validity bitmaps.
