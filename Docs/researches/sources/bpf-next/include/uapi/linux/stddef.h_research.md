# Research: sources/bpf-next/include/uapi/linux/stddef.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/stddef.h`
Purpose: UAPI helper macros for struct layout and flexible-array declarations. Important symbols: `__struct_group()`, `__DECLARE_FLEX_ARRAY()`, stubbed `__counted_by*` annotations, and `__kernel_nonstring`; optional dependency on `<linux/compiler_types.h>` under `__KERNEL__`. Integration role: shared layout utilities used by exported structs needing anonymous/named mirrored groups or union-safe flexible arrays. Risks/study: C vs C++ behavior differs intentionally, and these macros affect ABI-visible layout despite looking like compile-time helpers.
