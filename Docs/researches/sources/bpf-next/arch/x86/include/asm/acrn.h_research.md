# Research: sources/bpf-next/arch/x86/include/asm/acrn.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/acrn.h`
- Purpose: x86 ACRN hypervisor CPUID and hypercall interface definitions.
- Important symbols/config: CPUID leaves/features, `acrn_cpuid_base()`, `acrn_get_tsc_khz()`, and inline `acrn_hypercall{0,1,2}()` wrappers using `vmcall` with hypercall ID passed in `r8`.
- Dependencies/integration: depends on hypervisor CPUID discovery and x86 inline asm.
- Risks/study notes: ABI detail matters: GCC cannot constrain `r8` directly, so wrappers explicitly move the hypercall ID into `r8d`.
