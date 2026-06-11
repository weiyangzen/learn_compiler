# Research: sources/binutils-gdb/config/stdint.m4

Source group: `group-000167-d49da3a65c18`
Grouped report: `Docs/researches/groups/group-000167-d49da3a65c18_research.md`

## `sources/binutils-gdb/config/stdint.m4`
Contains two layers: `GCC_STDINT_TYPES`, which requires the Autoconf integer-type probes, and `GCC_HEADER_STDINT`, which generates a local stdint-compatible header such as `_stdint.h`. The macro searches `stdint.h`, `inttypes.h`, `sys/inttypes.h`, and `sys/types.h`, checks availability of `uintmax_t`, `uintptr_t`, `int_least32_t`, `int_fast32_t`, and `uint64_t`, falls back to size-based deduction via `AC_CHECK_SIZEOF`, then emits typedefs and guard macros through `AC_CONFIG_COMMANDS`. Integration-wise, this is ABI-relevant: it determines exact-width integer typedefs, pointer-sized integer types, and fallback definitions that other code can include deterministically. Main risks are historical platform heuristics, many cached state variables, compiler-specific fallbacks for 64-bit types, and generated-header behavior that can diverge from modern system headers if assumptions are wrong.
