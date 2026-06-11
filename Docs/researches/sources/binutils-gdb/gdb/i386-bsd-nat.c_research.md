# Research: sources/binutils-gdb/gdb/i386-bsd-nat.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-bsd-nat.c`
- Purpose: native register access for modern BSD i386 targets, including NetBSD-specific `ptrace` calling convention handling and optional XMM register support.
- Important symbols: `gdb_ptrace` abstracts pid/lwp differences; `i386bsd_r_reg_offset[]` maps GDB GPRs to `struct reg`; `have_ptrace_xmmregs` caches support for `PT_GETXMMREGS`; `i386bsd_fetch_inferior_registers`/`store_inferior_registers` are the public helpers.
- ABI/configuration: GPR supply uses `PT_GETREGS`; FPU path prefers FXSAVE/XMM via `PT_GETXMMREGS`/`PT_SETXMMREGS`, falling back to legacy `PT_GETFPREGS`/`PT_SETFPREGS`; missing segment-register fields are compiled out via `HAVE_STRUCT_REG_R_FS/GS`.
- Dependencies/integration: depends on BSD ptrace, `i387-tdep` save/restore helpers, `x86-bsd-nat`, and `i386-bsd-tdep` sigcontext offset globals.
- Risks: runtime feature probe for XMM is global state, so behavior assumes a uniform kernel capability for the session; older kernels with incomplete `struct reg` support intentionally expose gaps.
- Study notes: `INIT_GDB_FILE` mutates sigcontext offset globals by comparing them with live system headers, which is a notable native-build-time self-check.
