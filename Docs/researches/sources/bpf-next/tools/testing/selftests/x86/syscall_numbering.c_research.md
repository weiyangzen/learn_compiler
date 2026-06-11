# Research: sources/bpf-next/tools/testing/selftests/x86/syscall_numbering.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/syscall_numbering.c`
Purpose: large syscall-number ABI test for x86-64/x32 numbering, invalid ranges, high-bit handling, and ptrace interactions with `orig_rax`. Important symbols: `probe_syscall()`, `test_x32()`, `test_syscalls_common()`, `test_syscalls_with_x32()`, shared-memory `struct shared`, `enum ptrace_pass`, and `mess_with_syscall()`. Dependencies/integration: uses raw `syscall` inline asm, `/dev/null` for harmless syscalls, shared anonymous `mmap`, ptrace `GETREGS/SETREGS`, and `kselftest.h`-style reporting. Risks/study notes: this is one of the clearest tests of “MSB ignored / low bits define x64 vs x32” behavior; the ptrace phases deliberately fuzz return values and syscall numbers to verify kernel normalization and ABI exposure.
