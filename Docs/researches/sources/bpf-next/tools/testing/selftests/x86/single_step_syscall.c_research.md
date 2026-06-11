# Research: sources/bpf-next/tools/testing/selftests/x86/single_step_syscall.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/single_step_syscall.c`
Purpose: exercises x86 syscall paths with TF set, including `int80`, fast syscalls, and direct `SYSENTER`, to verify trap handling preserves TF semantics without looping or clearing state incorrectly. Important symbols: `sigtrap()`, `print_and_longjmp()`, `check_result()`, `fast_syscall_no_tf()`, `jmpbuf`, and build-time arch macros like `INT80_CLOBBERS`. Dependencies/integration: depends on `helpers.h` for `get_eflags/set_eflags` and signal setup; mixes libc `syscall()` with inline asm and optional 32-bit build paths (`CAN_BUILD_32`). Risks/study notes: direct `SYSENTER` intentionally violates ABI rules and expects fault recovery; the interesting kernel contract is that TF survives the syscall from user perspective while being handled safely inside CPL0.
