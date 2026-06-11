# Research: sources/bpf-next/tools/include/nolibc/stackprotector.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/stackprotector.h`
Purpose: stack protector runtime support for nolibc when compiler SSP is enabled.

Important symbols/configuration: `_NOLIBC_STACKPROTECTOR`, `__stack_chk_fail`, `__stack_chk_fail_local`, weak `__stack_chk_guard`, `__stack_chk_init()` using `getrandom`.

Dependencies/integration: depends on `compiler.h`, `sys.h`, `stdlib.h`; initialized from `_start_c()` in `crt.h`.

Risks/study notes: uses raw syscall macros specifically to avoid recursive protector instrumentation. If `getrandom` fails, guard falls back to XOR with its own address, which is weak but nonzero.
