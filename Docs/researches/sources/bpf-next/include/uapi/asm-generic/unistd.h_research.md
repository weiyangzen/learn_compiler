# Research: sources/bpf-next/include/uapi/asm-generic/unistd.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/unistd.h`
Purpose: master generic syscall-number table and syscall-dispatch macro layer for new architectures.

- Important symbols/config: dispatch macros `__SYSCALL`, `__SC_3264`, `__SC_COMP`, `__SC_COMP_3264`; hundreds of `__NR_*` assignments; arch feature gates like `__ARCH_WANT_TIME32_SYSCALLS`, `__ARCH_WANT_RENAMEAT`, `__ARCH_NOMMU`, `__ARCH_WANT_MEMFD_SECRET`; final `__NR_syscalls 472`; alias remapping between `__NR3264_*` and legacy names.
- Dependencies: `asm/bitsperlong.h`; downstream expansion requires syscall symbol names such as `sys_openat2`, `compat_sys_*`.
- Integration role: canonical numbering and compat selection layer for syscall tables, libc syscall stubs, seccomp filters, tracing tools, and generated syscall metadata.
- Risks: this is pure ABI surface. Conditional inclusion around time32/time64 and 32/64 duals is easy to misread; wrong macro environment yields different exported numbers/names. Unassigned gaps are intentional.
- Study notes: read it as a code generator input, not just constants. `__NR3264_*` entries abstract one slot whose implementation name depends on ABI width.
