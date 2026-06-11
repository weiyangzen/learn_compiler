# Research: sources/binutils-gdb/gdb/stap-probe.h

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/stap-probe.h`
- Purpose: small support header for SystemTap argument parsing state.
- Important symbols: `stap_parse_info` bundles the current parse cursor, expression builder (`expr_builder`), original argument string, expected argument type, `gdbarch`, and parenthesis depth.
- Dependencies: `parser-defs.h` plus forward-visible GDB type declarations from the include graph.
- Integration role: shared mutable context passed through the recursive-descent / precedence parser in `stap-probe.c`.
- Risks: fields are mostly raw pointers into caller-owned storage, so parsing assumes the backing strings and type objects remain valid throughout parse/evaluation setup.
- Study notes: this struct is effectively the parser state machine; `inside_paren_p` controls when whitespace is skipped.
