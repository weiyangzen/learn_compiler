# Research: sources/bpf-next/include/linux/libgcc.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libgcc.h`
Declares compiler runtime helpers used by the kernel (`__ashldi3`, `__muldi3`, `__cmpdi2`, etc.) and defines endian-sensitive `DWstruct`/`DWunion` layouts used by those routines. It optionally includes arch-specific overrides from `<asm/libgcc.h>`.

Integration role is fallback arithmetic/compiler-support ABI between generated code and kernel-provided libgcc-like routines. Risk is binary-layout sensitivity: the `DWstruct` field order depends on endianness, so callers/implementations must agree exactly.
