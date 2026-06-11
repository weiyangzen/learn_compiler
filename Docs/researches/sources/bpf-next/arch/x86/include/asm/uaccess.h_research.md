# Research: sources/bpf-next/arch/x86/include/asm/uaccess.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uaccess.h`
Purpose: top-level x86 user-memory access API, combining SMAP enable/disable, access checking, instrumented scalar get/put helpers, unsafe fast paths, and atomic user cmpxchg helpers.

Important symbols/configuration: chooses `uaccess_32.h` or `uaccess_64.h`; defines `get_user`, `__get_user`, `put_user`, `__put_user`, `user_access_begin/end`, `arch_unsafe_get_user`, `arch_unsafe_put_user`, `unsafe_try_cmpxchg_user`, `unsafe_copy_to_user`, and nofault kernel accessors. Large parts are split on `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_CC_HAS_ASM_GOTO_TIED_OUTPUT`, and `CONFIG_X86_32`. SMAP control uses `stac()/clac()` and `barrier_nospec()`.

Dependencies/integration: depends on exception-table macros, SMAP, TLB flush types, KASAN, instrumentation hooks, and compiler/asm feature support. This is a core boundary header between kernel and user address spaces.

Risks/study notes: nearly every macro encodes subtle calling-convention or fault-recovery behavior; incorrect use can silently drop access checks or mis-handle faults. The inline asm relies on architecture-specific register constraints and exception fixups, so compiler support macros materially change emitted code. `unsafe_*` helpers are only safe inside validated `user_access_begin/end` regions.
