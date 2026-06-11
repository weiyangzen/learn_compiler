# Research: sources/binutils-gdb/gdb/annotate.h

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/annotate.h`
- Declares the public annotation API and documents the three annotation modes: normal (`0`), source-location only (`1`), and verbose machine-readable annotations (`2`).
- Exposes a large surface of event emitters used throughout GDB, plus the mutable global `annotation_level`.
- `annotate_source_line` is explicitly documented as conditionally emitting output and conditionally updating current source state; that caveat is part of the contract, not an accident.
- Includes a small RAII helper, `annotate_arg_emitter`, wrapping `annotate_arg_begin`/`annotate_arg_end`.
- Study note: the header makes clear this subsystem is frontend protocol glue, not core debugger logic; most behavior is formatting and event timing rather than target semantics.
