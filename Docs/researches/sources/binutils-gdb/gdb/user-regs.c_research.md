# Research: sources/binutils-gdb/gdb/user-regs.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/user-regs.c`
- Purpose: implements per-frame “user visible” registers, combining global builtins with per-architecture appended registers and exposing name/regnum/value mapping plus a maintenance CLI.
- Important symbols: `struct user_reg`, `struct gdb_user_regs`, `append_user_reg`, `builtin_user_regs`, `user_regs_data` registry key, `user_reg_add_builtin`, `user_reg_add`, `user_reg_map_name_to_regnum`, `user_reg_map_regnum_to_name`, `value_of_user_reg`, `maintenance_print_user_registers`.
- Dependencies: `user-regs.h`, `frame.h`, `gdbtypes.h`, `arch-utils.h`, command/UI headers, `registry<gdbarch>`, architecture allocators `gdbarch_obstack` / `GDBARCH_OBSTACK_ZALLOC`.
- Integration role: sits between architecture register sets and user-facing commands/evaluation, assigning synthetic regnums after `gdbarch_num_cooked_regs` and resolving values lazily from a `frame_info_ptr`.
- Risks/study notes: ordering is ABI-like within GDB because appended user-register offsets must remain stable; name lookup intentionally lets real architecture registers shadow user registers with the same name.
