# Research: sources/binutils-gdb/gdb/mips64-obsd-tdep.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mips64-obsd-tdep.c`
- Purpose: OpenBSD/mips64 target-dependent ABI glue for core-file regsets, signal-trampoline unwinding, and shared-library setup.
- Important symbols/config: `MIPS64OBSD_NUM_REGS`, `mips64obsd_gregset`, `mips64obsd_iterate_over_regset_sections`, `mips64obsd_sigframe`, and `mips64obsd_init_abi`.
- Dependencies/integration: plugs into `gdbarch` via `set_gdbarch_iterate_over_regset_sections`, `tramp_frame_prepend_unwinder`, `obsd_init_abi`, and `set_solib_svr4_ops`; relies on `mips_regnum(gdbarch)` for architecture-specific PC/HI/LO register numbers.
- Risks/study notes: signal-frame recovery is hard-coded to OpenBSD offsets (`sigcontext_addr + ...`) and explicitly omits FP register unwinding. The code comments admit only n64 is real, but GDB’s ABI machinery still has to tolerate other ABI shapes.
