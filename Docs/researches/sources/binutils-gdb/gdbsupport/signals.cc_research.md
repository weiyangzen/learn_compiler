# Research: sources/binutils-gdb/gdbsupport/signals.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/signals.cc`
Purpose: translation layer between host signal numbers and GDB’s portable `enum gdb_signal`, plus string/name metadata.

Key symbols: static `signals[]` table from `gdb/signals.def`; `gdb_signal_to_symbol_string`, `gdb_signal_to_string`, `gdb_signal_to_name`, `gdb_signal_from_name`, `gdb_signal_from_host`, `gdb_signal_to_host_p`, `gdb_signal_to_host`, helper `do_gdb_signal_to_host`.

Dependencies/integration: heavy use of host preprocessor signal availability; also maps Mach exceptions and realtime signals using `REALTIME_LO/HI`.

Risks/study notes: large platform matrix means correctness depends on compile-time macros; realtime mapping assumes GDB enum blocks align to specific numeric ranges; unsupported reverse mappings warn and return zero.
