# Research: sources/bpf-next/arch/x86/include/asm/cpufeatures.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpufeatures.h`
- Purpose: master list of x86 capability and bug bit numbers.
- Important symbols: `NCAPINTS`, `NBUGINTS`, hundreds of `X86_FEATURE_*` and `X86_BUG_*` definitions spanning CPUID leaves plus Linux-synthesized bits.
- Dependencies/integration: this is the canonical numbering backing `x86_capability`, `/proc/cpuinfo`, alternative patching, mitigations, and driver matching.
- Risks/study notes: comments distinguish user-visible `/proc/cpuinfo` strings from internal-only bits; adding/changing entries has broad ABI/tooling impact because bit positions are stable contracts inside the kernel.
