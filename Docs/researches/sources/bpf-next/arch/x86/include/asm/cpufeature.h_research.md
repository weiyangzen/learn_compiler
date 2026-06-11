# Research: sources/bpf-next/arch/x86/include/asm/cpufeature.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/cpufeature.h`
- Purpose: runtime and static CPU feature test/manipulation API.
- Important symbols: CPUID word enum `cpuid_leafs`, `x86_cap_flags`, `x86_bug_flags`, `cpu_has`, `this_cpu_has`, `cpu_feature_enabled`, `boot_cpu_has`, `setup_force_cpu_cap()`, `_static_cpu_has()`, bug aliases.
- Dependencies/integration: relies on `boot_cpu_data.x86_capability`, generic bitops, and alternative patching to make `static_cpu_has()` patchable/cheap.
- Risks/study notes: distinction between `cpu_has()` and `cpu_feature_enabled()` matters: the latter models kernel-supported/usable features, not raw hardware presence.
