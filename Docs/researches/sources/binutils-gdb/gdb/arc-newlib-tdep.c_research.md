# Research: sources/binutils-gdb/gdb/arc-newlib-tdep.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-newlib-tdep.c`
- Adds Newlib-specific ARC OSABI support, mainly by setting the `longjmp` PC slot index in `arc_gdbarch_tdep`.
- `arc_newlib_osabi_sniffer` recognizes Newlib binaries heuristically by the presence of a `.ivt` section from ARC libgloss `crt0.S`.
- `arc_newlib_init_osabi` sets `tdep->jb_pc = 18`, matching Newlib’s `setjmp.S` layout.
- Integration is lightweight: it registers an ELF-flavour OSABI sniffer plus the `GDB_OSABI_NEWLIB` init hook.
- Risks/study notes: OSABI detection is heuristic and section-name based, so nonstandard bare-metal layouts may be missed or misclassified; the jump-buffer offset is ABI-fragile and tied to external assembly.
