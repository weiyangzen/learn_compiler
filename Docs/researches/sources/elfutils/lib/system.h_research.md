# Research: sources/elfutils/lib/system.h

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/lib/system.h`
Purpose: umbrella portability header for common includes, endian helpers, error wrappers, string/file I/O helpers, and small utility inlines. Important symbols/config: `error_exit`, `LE32/BE32`, `MAX/MIN`, `reallocarray` fallback, `startswith`, `validate_str`, retrying `pread/write/pwrite`, `eu_static_assert`, `xbasename`, and `#pragma GCC poison basename`. Dependencies: config/eu-config, system headers, either `<error.h>` or fallback `error()`. Integration role: foundational header consumed across lib/, libasm/, and libcpu/. Risks/study notes: it intentionally poisons plain `basename`, which can break third-party code included afterward; many helpers assume GNU/POSIX availability.
