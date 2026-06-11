# Research: sources/bpf-next/tools/include/vdso/unaligned.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/vdso/unaligned.h`
- Purpose: safe unaligned load/store helpers for VDSO code using `memcpy` instead of aliasing-unsafe casts.
- Important symbols: `__get_unaligned_t(type, ptr)`, `__put_unaligned_t(type, val, ptr)`.
- Dependencies: `<linux/compiler_types.h>` for `__unqual_scalar_typeof`, `__always_unused`.
- Integration role: allows VDSO code to access packed or unaligned data without UB and without relying on kernel-only helpers.
- Risks: macro-heavy and type-sensitive; requires compiler builtins support; comments indicate sanitiser considerations.
- Study notes: good example of kernel style for “portable, optimizer-friendly, UB-avoiding” unaligned access.
