# Research: sources/bpf-next/lib/zstd/common/zstd_deps.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/zstd_deps.h`
- Purpose: kernel-adapted dependency shim replacing libc features with Linux or compiler builtins, and optionally exposing malloc/math/assert/debug facilities via feature defines.
- Important symbols/configuration: always-on `ZSTD_memcpy/memmove/memset`; optional blocks gated by `ZSTD_DEPS_NEED_MALLOC`, `ZSTD_DEPS_NEED_MATH64`, `ZSTD_DEPS_NEED_ASSERT`, `ZSTD_DEPS_NEED_IO`, `ZSTD_DEPS_NEED_STDINT`. `ZSTD_malloc/calloc` are stubbed to always fail.
- Dependencies: kernel headers like `linux/limits.h`, `linux/math64.h`, `linux/kernel.h`, `linux/printk.h`.
- Integration role: isolates the zstd codebase from libc and makes kernel integration explicit. Math and assert helpers are pulled in only when requested before inclusion.
- Risks: allocation macros intentionally returning `NULL` mean any path assuming default heap allocation will fail unless the caller provides custom memory or static workspace. Include-order matters because capability macros must be defined before inclusion.
- Study notes: the conditional sections explain the repo’s portability strategy: low-level code declares needs via macros, then this header materializes the minimal kernel-backed replacements.
