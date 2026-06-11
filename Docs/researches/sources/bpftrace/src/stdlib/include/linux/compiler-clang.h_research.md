# Research: sources/bpftrace/src/stdlib/include/linux/compiler-clang.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/compiler-clang.h`
- Purpose: Clang-specific compiler feature/attribute glue layered under the generic compiler abstraction.
- Important symbols: redefined `__cleanup`, sanitizer toggles (`__SANITIZE_ADDRESS__`, `__no_sanitize_address`, `__no_kmsan_checks`, `__no_sanitize_coverage`), warning-control helpers (`__diag_*`), asm constraint overrides (`ASM_INPUT_G`, `ASM_INPUT_RM`), `KASAN_ABI_VERSION`, and `CC_HAS_TYPEOF_UNQUAL`.
- Dependencies: only valid via `linux/compiler.h`; expects kernel config macros and Clang feature probes (`__has_feature`, `__clang_major__`).
- Integration role: normalizes Clang behavior to Linux kernel expectations, especially around sanitizers and pragma diagnostics.
- Risks/study notes: heavily version/feature dependent; behavior changes with compiler version rather than source changes, so portability debugging often starts here.
