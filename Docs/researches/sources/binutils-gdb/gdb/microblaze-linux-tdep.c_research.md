# Research: sources/binutils-gdb/gdb/microblaze-linux-tdep.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/microblaze-linux-tdep.c`
- Purpose: Linux OSABI layer for MicroBlaze, adding Linux-specific breakpoint removal, shared-library handling, and signal-trampoline unwinding.
- Important symbols/config: `microblaze_linux_memory_remove_breakpoint`, `microblaze_linux_sigtramp_cache`, `microblaze_linux_sighandler_tramp_frame`, and `microblaze_linux_init_abi`.
- Dependencies: core MicroBlaze arch support, Linux ABI initialization, SVR4 solib support, tramp-frame unwinding, and target memory read/write hooks.
- Integration role: extends generic MicroBlaze architecture with Linux runtime behavior and registers itself with `gdbarch_register_osabi`.
- Risks: breakpoint removal deliberately refuses to restore shadow bytes if inferior code changed under the breakpoint; trampoline recognition depends on exact instruction patterns and fixed offsets into saved signal context.
- Study notes: read alongside `microblaze-tdep.c`; this file is narrow and mostly OSABI glue layered on top of the architecture core.
