# Research: sources/binutils-gdb/gdb/nat/mips-linux-watch.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/mips-linux-watch.c`
- Purpose: MIPS Linux hardware watchpoint register manipulation, capability probing, and packing of GDB watchpoints into kernel watch registers.
- Important symbols/configuration: register accessors `mips_linux_watch_get_*`/`set_*`, lazy probe `mips_linux_read_watch_registers`, type mapping `mips_linux_watch_type_to_irw`, mask helper `fill_mask`, fitting algorithm `mips_linux_watch_try_one_watch`, and bulk writer `mips_linux_watch_populate_regs`.
- Dependencies/integration: depends on `PTRACE_GET_WATCH_REGS` data structures from the header and `enum target_hw_bp_type`.
- Risks/study notes: the packing logic is non-trivial; it first tries coverage by existing entries, then free slots, then multi-register splitting. Correct handling depends on kernel-reported style, valid-count, and mask bits.
