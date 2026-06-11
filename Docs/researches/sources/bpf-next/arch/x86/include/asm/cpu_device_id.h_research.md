# Research: sources/bpf-next/arch/x86/include/asm/cpu_device_id.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpu_device_id.h`
- Purpose: macro DSL for matching x86 CPUs by vendor/family/model/stepping/feature/type.
- Important symbols: VFM encoding helpers `VFM_*`, `VFM_MAKE`, match macros `X86_MATCH_CPU`, `X86_MATCH_VENDOR_FAM_MODEL`, `X86_MATCH_VFM_*`, `x86_match_cpu()`, `x86_match_min_microcode_rev()`.
- Dependencies/integration: feeds drivers and mitigation code that want declarative CPU tables similar to PCI IDs.
- Risks/study notes: comments explain why `<linux/bitfield.h>` is avoided in initializers; `driver_data` is stored as `unsigned long`, so pointer/int casting conventions matter.
