# Research: sources/bpf-next/arch/x86/include/asm/msr-index.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/msr-index.h`
- Purpose: master catalog of x86 MSR numbers and bit definitions.
- Key symbols/config: enormous set of `MSR_*` constants spanning EFER, PAT/MTRR, MCE, PMU, VMX/SVM, Hyper-V-related state, speculative-mitigation MSRs, SEV/SNP bits, RAPL, CET, PT, etc.
- Dependencies/integration: foundational include for MSR access across the x86 kernel, KVM, perf, mitigations, boot code, and vendor features.
- Risks: this header is effectively an architectural database; wrong values or masks would silently corrupt hardware programming. Some bits are synthesized/virtualization-facing (`ARCH_CAP_ITS_NO`).
- Study notes: treat it as categorized reference data, not logic. Nearby comments usually indicate whether a bit is architectural, model-specific, guest-synthesized, or reserved.
