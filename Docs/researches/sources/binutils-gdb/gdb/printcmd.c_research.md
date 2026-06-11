# Research: sources/binutils-gdb/gdb/printcmd.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/printcmd.c`
- Purpose: implements most CLI value-printing/examination behavior in GDB: `print`, `call`, `output`, `set`, `x`, `display`, `printf`, `eval`, `info address`, `info symbol`, plus memory-tag subcommands.
- Important state: `last_format`, `last_size`, `last_count`, `last_print_tags`, `next_type`, `next_address`, `last_examine_value`, `all_displays`, and tunables `max_symbolic_offset` / `print_symbol_filename`. These persist command defaults and auto-display state across CLI interactions.
- Core parsing/formatting path: `decode_format` parses `/FMT`; `format_to_type` maps format+size to builtin types; `print_formatted` dispatches between typed `value_print` and raw scalar formatting; `print_scalar_formatted` is the low-level formatter for integers/floats/chars/addresses with endian, width, fixed-point, biased-range, and pointer-width handling.
- Address/symbol integration: `print_address_symbolic`, `build_address_symbolic`, `print_address`, `print_address_demangle`, and `set_next_address` connect printing to symbol tables, minimal symbols, overlays, demangling, and convenience variables `$_` / `$__`.
- Memory examination path: `x_command` drives `do_examine_next_address`, which supports forward/backward scans, instruction disassembly, string backtracking, lazy memory fetch via `value_at_lazy`, branch-delay-slot handling, and optional memory-tag range output through `gdbarch_*memtag*` hooks.
- Auto-display path: `display` objects store parsed expression, source string, block/program-space scope, enable bit, and format; `do_one_display` reparses when architecture/objfile context changes and `clear_dangling_display_expressions` invalidates cached expressions on objfile unload.
- Dependencies: heavy coupling to expression parsing/evaluation, value printing, symtabs/objfiles/overlays, CLI option processing, disassembly, charset conversion, memory-tag target hooks, UI styling/output, and inferior/frame selection.
- Risks/study notes: this file mixes command registration, parsing, target memory access, symbol lookup, and UI concerns in one large unit. Watch stateful defaults, architecture-sensitive reparsing, partial/lazy value fetches, backward string/instruction heuristics, and the many places where convenience variables or `next_address` are mutated as side effects.
