# Research: sources/bpf-next/arch/x86/include/asm/cpuid/api.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpuid/api.h`
- Purpose: raw and wrapped CPUID access API, including subleaf helpers and hypervisor/base discovery.
- Important symbols: `native_cpuid()`, `cpuid()`, `cpuid_count()`, `cpuid_eax/ebx/ecx/edx`, `cpuid_leaf/subleaf` macros, `cpuid_function_is_indexed()`, `cpuid_base_hypervisor()`, `cpuid_leaf_0x2()`, `for_each_cpuid_0x2_desc()`, `cpuid_amd_hygon_has_l3_cache()`.
- Dependencies/integration: may route through paravirt `__cpuid`; descriptor parsing depends on tables in `cpuid/types.h`.
- Risks/study notes: the `memcmp` avoidance comment in `cpuid_base_hypervisor()` is important for early boot/instrumentation safety; `cpuid_leaf_0x2()` sanitizes invalid descriptor bytes before iteration.
