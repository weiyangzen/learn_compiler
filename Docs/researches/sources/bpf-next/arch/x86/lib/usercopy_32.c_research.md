# Research: sources/bpf-next/arch/x86/lib/usercopy_32.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/lib/usercopy_32.c`
- Purpose: 32-bit low-level usercopy and user clear routines, including Intel-tuned fast paths and nontemporal copy support.
- Important symbols: `movsl_mask`, `clear_user()`, `__clear_user()`, `__copy_user_ll()`, `copy_from_user_inatomic_nontemporal()`, Intel-specific `__copy_user_intel()` and `__copy_user_intel_nocache()`, plus `__copy_user` macro.
- Dependencies/integration: Relies on user-access bracketing (`__uaccess_begin_nospec`, `user_access_begin/end`), exception-table fixups, CPU feature checks, and `CONFIG_X86_INTEL_USERCOPY`.
- Risks/study notes: Return value is remaining byte count, not copied byte count. The Intel fast paths are deeply unrolled and exception-table dense; auditing fault recovery paths is more important than the copy loops themselves.
