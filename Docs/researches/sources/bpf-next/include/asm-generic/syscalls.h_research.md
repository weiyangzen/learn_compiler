# Research: sources/bpf-next/include/asm-generic/syscalls.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/syscalls.h`
- Purpose: generic syscall prototype declarations for common arch-overridable syscalls.
- Key symbols: `sys_mmap2`, `sys_mmap`, `sys_rt_sigreturn`.
- Dependencies/integration: allows archs with differing calling conventions to override by defining these names first.
- Risks/study notes: prototype compatibility is ABI-critical for syscall entry code generation.
