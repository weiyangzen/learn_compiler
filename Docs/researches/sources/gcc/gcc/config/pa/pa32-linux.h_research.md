# Research: sources/gcc/gcc/config/pa/pa32-linux.h

## Purpose
This header overlays the generic PA target for 32-bit ELF Linux. It disables SOM assumptions, fixes Linux-specific ctor/crt behavior, adjusts ABI-visible types and alignment, and overrides a few code-generation decisions that differ from the generic PA defaults.

## Important APIs/Data Structures
- `CTOR_LIST_BEGIN`: emits a forced reference to `__canonicalize_funcptr_for_compare` in `crtbegin.o`.
- `CRT_CALL_STATIC_FUNCTION`: PIC-safe startup helper used in `crtstuff` builds, saving and restoring the PIC register around a branch-and-link.
- Macro overrides for `ENDFILE_SPEC`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `MALLOC_ABI_ALIGNMENT`, `JUMP_TABLES_IN_TEXT_SECTION`, and `TARGET_ASM_SELECT_RTX_SECTION`.

## Control Flow
- The file first forces `TARGET_ELF32 = 1`, turning off generic SOM defaults.
- During crt object builds, `CRT_CALL_STATIC_FUNCTION` emits inline asm that switches section, calls the target function, preserves `%r19`, and returns to text.
- End-of-link behavior is modified so `libgcc.a` is always pulled in for required PA ELF helper symbols.
- Section selection for jump tables and function references in COMDAT groups is redirected to PA ELF-specific logic.

## Dependencies
- Assumes generic PA definitions from `pa.h`.
- Depends on crt support code (`crtstuff.c`) conventions and PA helper `pa_elf_select_rtx_section`.
- Relies on Linux ELF linking conventions and the `__canonicalize_funcptr_for_compare` runtime helper.

## Integration Points
- Participates in startup/termination object generation for Linux PA32.
- Influences ABI-visible `wchar_t` and heap alignment behavior for libc and POSIX types.
- Changes jump-table placement and section selection, which affects unwind correctness and COMDAT handling.

## Risks
- The PIC preservation sequence in `CRT_CALL_STATIC_FUNCTION` is fragile and register-specific.
- Comments document unwind breakage if jump tables are placed in `.text` for non-PIC code, so section-selection regressions are high risk.
- Linux ABI compatibility depends on the widened malloc alignment and `wchar_t` overrides remaining in sync with system expectations.

## Test/Build Signals
- Linux PA crt object builds and link tests exercise `CTOR_LIST_BEGIN` and `CRT_CALL_STATIC_FUNCTION`.
- ABI tests around `wchar_t`, pthread types, and COMDAT section placement are relevant signals.
- Assembly diffs for PIC vs non-PIC jump table placement are a direct validation point.
