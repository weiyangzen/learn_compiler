# Research: sources/bpf-next/arch/x86/include/asm/emulate_prefix.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/emulate_prefix.h`
- Purpose: defines magic byte prefixes used by hypervisors to trigger instruction emulation.
- Important symbols: `__XEN_EMULATE_PREFIX`, `__KVM_EMULATE_PREFIX`.
- Dependencies/integration: consumed by low-level paravirt/hypervisor interaction code.
- Risks/study notes: comment notes these sequences are not ideal whole-instruction encodings; instruction stream disruption is intentional tradeoff.
