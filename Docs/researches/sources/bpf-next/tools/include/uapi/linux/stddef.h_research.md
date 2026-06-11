# Research: sources/bpf-next/tools/include/uapi/linux/stddef.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/stddef.h`
- Purpose: kernel UAPI convenience macros for inline, grouped structs, flexible arrays, counted-by annotations, and `__kernel_nonstring`.
- Important symbols: `__always_inline`, `__struct_group`, `__DECLARE_FLEX_ARRAY`, empty `__counted_by*` fallbacks.
- Dependencies: none beyond preprocessor environment.
- Integration role: allows exported headers to use modern kernel struct-pattern macros while remaining consumable by userspace and C++.
- Risks: C and C++ behavior diverges, especially flexible arrays and anonymous tagged structs; macros affect layout-generation and should not be “simplified” casually in ABI structs.
- Study notes: this is compatibility glue, not libc `stddef.h`; useful for understanding odd anonymous union/struct patterns in newer headers.
