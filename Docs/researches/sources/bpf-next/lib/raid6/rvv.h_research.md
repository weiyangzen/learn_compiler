# Research: sources/bpf-next/lib/raid6/rvv.h

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/rvv.h`
- Purpose: shared RVV support header for kernel and userspace test builds.
- Important symbols: `rvv_has_vector()` runtime capability check; `RAID6_RVV_WRAPPER(_n)` macro that emits wrapper functions plus a `raid6_calls` descriptor named `raid6_rvvx##_n`.
- Dependencies/config: under `__KERNEL__` uses `<asm/vector.h>` for `kernel_vector_begin/end`; in userspace it stubs those and detects vector support with `getauxval(AT_HWCAP) & COMPAT_HWCAP_ISA_V`.
- Integration role: centralizes vector-context management and backend registration so `rvv.c` only defines the raw implementations.
- Risks: wrappers cast `size_t` to `unsigned long`, so the implementation assumes that width is sufficient on supported targets; userspace detection path is only as good as libc/auxv support.
- Study notes: exported backend names are `"rvvx1"`, `"rvvx2"`, `"rvvx4"`, `"rvvx8"`; priority is fixed at `0`, so selection ordering versus other backends is defined elsewhere.
