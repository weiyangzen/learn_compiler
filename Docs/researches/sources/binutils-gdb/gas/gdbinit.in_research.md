# Research: sources/binutils-gdb/gas/gdbinit.in

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/gdbinit.in`
Purpose: GDB convenience script for debugging GAS.

Important symbols/configuration: adds source directories via `dir @srcdir@` and `dir .`; installs breakpoints on diagnostic helpers (`as_warn`, `as_bad`, `as_fatal`, `as_assert`, `as_abort`, `abort`); defines helper commands `pe`, `ps`, `pf` calling GAS-specific printers.

Dependencies/integration: assumes matching debug symbols and helper functions like `print_expr`, `print_symbol_value`, `print_fixup` exist in the built binary.

Risks: command helpers are not self-contained; if those printing helpers are absent, the script partially fails. `@srcdir@` requires configure substitution.

Study notes: useful as a debugging entrypoint for parse/fixup/expression work, not build/runtime logic.
