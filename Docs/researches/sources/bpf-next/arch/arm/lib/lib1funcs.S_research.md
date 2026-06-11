# Research: sources/bpf-next/arch/arm/lib/lib1funcs.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/lib1funcs.S`
Large collection of integer divide/mod runtime helpers: `__udivsi3`, `__umodsi3`, `__divsi3`, `__modsi3`, AEABI aliases, and `{u,i}divmod` wrappers. The key macros are `ARM_DIV_BODY`, `ARM_DIV2_ORDER`, and `ARM_MOD_BODY`; configs like `CONFIG_ARM_PATCH_IDIV` affect alignment. Integration role is compiler-runtime support for software division; divide-by-zero routes to `__div0`.
