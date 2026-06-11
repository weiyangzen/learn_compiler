# Research: sources/bpf-next/lib/ubsan.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/ubsan.c`
Purpose: runtime reporting layer for UBSAN violations in the kernel. It either maps trap codes to human-readable strings or, in non-trap mode, formats detailed reports for specific sanitizer handlers.

Important symbols/config: `report_ubsan_failure()` is built only under `CONFIG_UBSAN_TRAP` or `CONFIG_UBSAN_KVM_EL2`; the bulk of handler implementations is under `!CONFIG_UBSAN_TRAP`. Core helpers include `suppress_report()`, `ubsan_prologue()`, `ubsan_epilogue()`, type/value decoding helpers, and exported `__ubsan_handle_*` entry points matching Clang ABI.

Dependencies/integration: depends on definitions from local [`ubsan.h`](#) and kernel reporting facilities (`pr_err`, stack dump, `check_panic_on_warn`). It also integrates with KUnit via `kunit_fail_current_test()` so sanitizer hits fail the current test immediately.

Risks/study notes: duplicate suppression uses a “reported” bit embedded in source-location fields, which is endian-sensitive and carefully masked. Several handlers temporarily widen user-access permissions with `user_access_save/restore()`, which matters when formatting bad pointers/values in fault-prone contexts.
