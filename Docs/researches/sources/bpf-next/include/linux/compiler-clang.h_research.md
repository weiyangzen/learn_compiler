# Research: sources/bpf-next/include/linux/compiler-clang.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/compiler-clang.h`
Purpose: Clang-specific compiler feature/attribute normalization layered under `compiler_types.h`.

- Important symbols: redefined `__cleanup`, sanitizer feature shims (`__SANITIZE_ADDRESS__`, `__SANITIZE_THREAD__`, `__SANITIZE_MEMORY__`), no-sanitize attributes, asm constraint overrides (`ASM_INPUT_G`, `ASM_INPUT_RM`, `ASM_OUTPUT_RM`), diagnostic pragma helpers, `KASAN_ABI_VERSION`, `CC_HAS_TYPEOF_UNQUAL`.
- Configuration: `CONFIG_ARCH_USE_BUILTIN_BSWAP` and sanitizer feature detection via `__has_feature(...)`.
- Dependencies: must only be included via `<linux/compiler.h>` after base compiler macros exist.
- Integration role: hides Clang version quirks from the rest of the tree so generic compiler code can use stable macros.
- Risks: many definitions emulate newer Clang/GCC-style macros on older Clang; behavior depends on precise compiler feature detection. Sanitizer attribute semantics differ from GCC and are normalized here.
- Study notes: this header is mostly policy around toolchain bugs/behavior changes, especially cleanup warnings, coverage, KMSAN, and asm constraint quality.
