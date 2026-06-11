# Research: sources/binutils-gdb/gdb/nat/i386-linux.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/i386-linux.c`
- Purpose: defines the runtime capability variable tracking `PTRACE_GETFPXREGS` support on the current Linux host.
- Important symbols/configuration: global `tribool have_ptrace_getfpxregs`, initialized to `TRIBOOL_UNKNOWN` when the build has `HAVE_PTRACE_GETFPXREGS`, otherwise `TRIBOOL_FALSE`.
- Dependencies/integration: implementation companion to `nat/i386-linux.h`; runtime users can downgrade/upgrade the tri-state after probing the kernel.
- Risks/study notes: the distinction between header support and kernel/CPU support is explicit; pre-SSE kernels/CPUs can still reject the request even when the macro exists.
