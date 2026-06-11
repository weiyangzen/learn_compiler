# Research: sources/bpf-next/arch/x86/include/asm/sev.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sev.h`
- Large AMD SEV/SEV-ES/SEV-SNP interface header. Defines emulation/result types, SNP guest message formats, secrets page, SVSM call structs, page-validation helpers, and many guest/host APIs with config-gated stubs.
- Depends on `sev-common.h`, `set_memory.h`, `svm.h`, instruction decoding, and CoCo support; integration spans #VC handling, GHCB protocol, encrypted/shared memory transitions, attestation, secure TSC, kexec, and host RMP operations. High-risk areas: hardware instruction wrappers (`pvalidate`, `rmpadjust`), packed firmware-defined layouts, extensive config fallback behavior, and many flows that mix encryption state, page tables, and hypervisor protocol.
