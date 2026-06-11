# Research: sources/bpf-next/include/asm-generic/seccomp.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/seccomp.h`
- Purpose: generic syscall-number aliases used by seccomp “mode 1” strict filter setup.
- Key symbols/config: `__NR_seccomp_{read,write,exit,sigreturn}` and compat 32-bit variants, plus `get_compat_mode1_syscalls()` under `CONFIG_COMPAT`.
- Dependencies/integration: depends on `linux/unistd.h`; seccomp core uses these syscall numbers to enforce the strict allowlist.
- Risks/study notes: if an arch has nonstandard syscall numbering for strict-mode calls, it must override these macros.
