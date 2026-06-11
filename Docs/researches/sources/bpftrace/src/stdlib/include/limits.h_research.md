# Research: sources/bpftrace/src/stdlib/include/limits.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/limits.h`
Purpose: Clang-style integer limits header that reasserts compiler-known widths after optionally including the system header. Important symbols/configuration: blocks GCC’s recursive limits include via `_GCC_LIMITS_H_`, optionally `#include_next <limits.h>` for hosted builds, then undefines and redefines standard limits (`SCHAR_MAX`, `INT_MIN`, `ULONG_MAX`, `CHAR_BIT`, `LLONG_*`, GNU `LONG_LONG_*`) from builtin macros like `__INT_MAX__` and `__CHAR_BIT__`. Integration role: provides a deterministic compiler-resource-header version of `<limits.h>` while still letting hosted systems contribute POSIX extras first. Risks/study notes: correctness assumes compiler builtins match the actual target ABI; `MB_LEN_MAX` is forced to `1` only if not already defined, so locale/multibyte richness is intentionally not modeled here.
