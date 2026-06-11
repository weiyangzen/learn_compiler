# Research: sources/bpf-next/tools/arch/x86/include/asm/cpufeatures.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/cpufeatures.h`
- Master x86 feature/bug bit catalog for tools-side consumers. `NCAPINTS`/`NBUGINTS` size the bitspace; `X86_FEATURE_*` entries are grouped by CPUID leaf/word; `X86_BUG_*` entries extend the namespace after `NCAPINTS*32`.
- Comments encode user-visible behavior: quoted strings become `/proc/cpuinfo` names, and synthetic/Linux-defined flags coexist with raw hardware flags. Integration points are broad: alternative patching, CPU capability checks, feature-name generation, and tooling that must match kernel numbering exactly. Risk is index stability: adding/reordering bits changes ABI-like numeric contracts and the file explicitly requires keeping `kernel/cpu/cpuid-deps.c` in sync.
