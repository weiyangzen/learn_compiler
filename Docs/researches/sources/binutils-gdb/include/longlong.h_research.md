# Research: sources/binutils-gdb/include/longlong.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/longlong.h`
- Purpose: portability layer for multiword integer arithmetic used by low-level runtime and toolchain code. It defines macros for two-word add/sub, wide multiply, divide-with-remainder, and bit scans, selecting per-CPU inline asm/builtins and falling back to C.
- Important symbols/config: caller must provide `UWtype`, `UHWtype`, `UDWtype`, `W_TYPE_SIZE`, plus fixed-width aliases like `USItype`/`UDItype`; core helpers are `umul_ppmm`, `udiv_qrnnd`, `add_ssaaaa`, `sub_ddmmss`, `count_leading_zeros`, `count_trailing_zeros`, `__umulsidi3`, and fallback `__udiv_qrnnd_c`.
- Dependencies/integration: depends on GCC-style builtins/inline asm and an external `__clz_tab[256]`; some targets also depend on helper functions like `__udiv_qrnnd`, `__udiv_w_sdiv`, `__mulsi3`/`__muldi3`, `__udiv_qrnnd_16`. This is a shared ABI-sensitive header for libgcc/glibc/binutils-style low-level arithmetic.
- Risks: heavy macro use means argument side effects would be dangerous; correctness depends on exact type widths and endian/ABI assumptions; architecture branches are easy to bit-rot; several paths rely on undocumented target constraints or helper-call clobber behavior.
- Study notes: read this as a dispatch table from architecture feature macros to arithmetic primitives, then study the generic C fallbacks at the end to understand the intended semantics independent of target asm.
