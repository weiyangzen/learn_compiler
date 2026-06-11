# Research: sources/bpf-next/tools/perf/util/libunwind/arm64.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/libunwind/arm64.c`
Builds the arm64-specific libunwind backend by defining arch macros, including the generic and arch-specific unwind sources directly, and exporting `arm64_unwind_libunwind_ops`. Important configuration points are `REMOTE_UNWIND_LIBUNWIND`, the `LIBUNWIND__ARCH_REG_ID` macro binding, and optional `NO_LIBUNWIND_DEBUG_FRAME_AARCH64` propagation. Dependencies are the generic unwind headers, libunwind AArch64 headers, arm64 perf register definitions, and included source files. Integration role is compile-time specialization rather than runtime logic. Risk is mostly build/configuration fragility due to macro-driven source inclusion.
