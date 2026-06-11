# Research: sources/binutils-gdb/gdb/mi/mi-cmd-stack.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-cmd-stack.c`
- Purpose: implements MI stack, locals, arguments, variables, frame-selection, and frame-filter control commands.
- Important symbols/config: global `frame_filters`; command handlers `mi_cmd_stack_list_frames`, `mi_cmd_stack_info_depth`, `mi_cmd_stack_list_locals`, `mi_cmd_stack_list_args`, `mi_cmd_stack_list_variables`, `mi_cmd_stack_select_frame`, `mi_cmd_stack_info_frame`; helpers `list_args_or_locals`, `list_arg_or_local`, `parse_frame_specification`.
- Dependencies: frame APIs, symbol/block iteration, Python/extension frame filters, value printing, MI print-value parsing.
- Integration role: central MI stack presentation layer, with optional delegation to external language frame filters and fallback to built-in walkers/printers.
- Risks: command semantics are subtle around `--no-frame-filters`, `--skip-unavailable`, and `PRINT_VALUES`; `parse_frame_specification` treats an expression first as a level, then as an address for backward compatibility, which is surprising; unavailable/scalar-partial-value logic is nuanced.
- Study notes: the file cleanly separates frame traversal from per-symbol formatting, and is a good reference for how MI chooses between raw/internal stack views and extension-driven filtered views.
