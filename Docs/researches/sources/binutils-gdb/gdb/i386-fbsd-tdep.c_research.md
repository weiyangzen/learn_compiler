# Research: sources/binutils-gdb/gdb/i386-fbsd-tdep.c

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-fbsd-tdep.c`
- Purpose: FreeBSD/i386 ABI description for regset layouts, signal trampoline unwinding, TLS base lookup, and core-file register note handling.
- Important symbols: `i386_fbsd_gregmap`, `i386_fbsd_segbases_regmap`, `i386_fbsd_mcregmap`; exported `i386_fbsd_gregset`; tramp unwinders `i386_fbsd_sigframe` and `i386_fbsd64_sigframe`; `i386_fbsd_core_read_xsave_info`; `i386fbsd_iterate_over_regset_sections`; `i386fbsd_get_thread_local_address`; `i386fbsd_init_abi`.
- Dependencies: generic i386/i387 tdep, FreeBSD ABI helpers, SVR4 solib support, BFD section access for `.reg-xstate`, trampoline framework, `inferior` register fetches for `%gsbase`.
- Integration role: installs FreeBSD-specific gdbarch hooks for core description, XSAVE layout discovery, note emission, TLS resolution, and signal-frame unwinding.
- Risks: hard-coded offsets/sizes (`I386_SIGFRAME_UCONTEXT_OFFSET`, `I386_UCONTEXT_MCONTEXT_OFFSET`, `I386_SIZEOF_MCONTEXT_T`, XSAVE XCR0 offset) must track kernel/user ABI exactly; floating-point state in signal frames is explicitly not reconstructed here.
- Study notes: this file defines how FreeBSD core notes and signal contexts map into GDB’s register model; compare its regset note names (`.reg`, `.reg2`, `.reg-x86-segbases`, `.reg-xstate`) with the native file’s ptrace paths.
