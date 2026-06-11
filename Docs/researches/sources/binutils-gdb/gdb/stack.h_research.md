# Research: sources/binutils-gdb/gdb/stack.h

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/stack.h`
- Purpose: public declarations for stack-printing helpers, local/arg iteration utilities, and last-displayed-SAL accessors.
- Important symbols: `find_frame_funname`, `iterate_over_block_arg_vars`, `iterate_over_block_local_vars`, `get_user_print_what_frame_info`, `frame_show_address`, `get_last_displayed_*`, and `frame_apply_all_cmd_completer`.
- Dependencies: relies on many GDB types (`frame_info_ptr`, `symbol`, `block`, `symtab_and_line`, `print_what`, `completion_tracker`) being available from prior includes.
- Integration role: thin interface layer consumed by other debugger subsystems that need frame naming, local iteration, or the “last displayed source location” cache.
- Risks: like several GDB headers, it is declaration-only and not self-contained; standalone inclusion would require a wider include context.
- Study notes: most functions are wrappers around state maintained in `stack.c`; the header is useful mainly to locate extension points rather than to understand behavior.
