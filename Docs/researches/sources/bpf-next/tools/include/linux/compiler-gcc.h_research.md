# Research: sources/bpf-next/tools/include/linux/compiler-gcc.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/compiler-gcc.h`
Purpose: GCC/clang-attribute helpers used underneath `compiler.h`. Important symbols: `GCC_VERSION`, `fallthrough`, `__compiletime_error`, `__must_be_array`, and common attributes like `__pure`, `__packed`, `__aligned`, `__printf`, `__scanf`. Dependencies/integration: intended only via `linux/compiler.h`, enforced by the include guard check. Risk/study note: behavior depends on compiler support for `__has_attribute`; attribute gaps degrade checks to weaker forms.
