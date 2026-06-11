# Research: sources/binutils-gdb/gdb/sparc64-sol2-tdep.c

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/sparc64-sol2-tdep.c`
- Purpose: Solaris/UltraSPARC GDB target glue. It binds Solaris core-file register layouts, Solaris signal-trampoline unwinding, and Solaris-specific ABI hooks onto the generic SPARC64 target code.
- Important symbols: `sparc64_sol2_gregmap`/`sparc64_sol2_fpregmap` encode Solaris `<sys/regset.h>` offsets; `sparc64_sol2_sigtramp_frame_cache` reconstructs saved registers from `ucontext_t`; `sparc64_sol2_init_abi` installs regsets, unwinder, SVR4 solib handling, PLT size, and disables software next-PC stepping.
- Dependencies: generic frame/unwind APIs, `trad-frame`, `sol2-tdep.h`, `sparc64-tdep.h`, and `solib-svr4.h`. The regset supply/collect callbacks are thin wrappers over generic SPARC64 helpers.
- Integration role: registered via `gdbarch_register_osabi(..., GDB_OSABI_SOLARIS, ...)`, so this file is the Solaris OSABI overlay on top of the base SPARC64 architecture.
- Risks: many offsets and sizes are hard-coded ABI facts (`ucontext` member offsets, gregset/fpregset sizes, register-window flush flag location). If Solaris kernel/user ABI layouts drift, unwind and core register reconstruction break silently.
- Study notes: the sigtramp path is the main Solaris-specific logic; compare it against `sparc64-tdep.c` for the generic unwind/register behavior it extends.
