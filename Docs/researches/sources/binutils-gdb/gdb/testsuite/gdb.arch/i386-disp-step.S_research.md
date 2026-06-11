# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-disp-step.S`
Purpose: opcode corpus for i386 displaced stepping, covering `call`/`ret`, prefixed absolute jump, `int $0x80`, prefixed syscall, and prefixed `int3`. Important labels include `test_call`, `test_ret`, `test_prefixed_abs_jump`, `test_syscall`, `test_prefixed_syscall`, `test_int3`, and matching `_end` markers used as probe/stop points. Dependencies are assembler/linker plus libc `exit`; integration role is to give GDB precise label-addressed stepping targets. Risk/study note: many instructions are intentionally unnatural (`ds` prefix, `repz`/`repnz` before traps) to stress relocation/decoder edge cases rather than real codegen.
