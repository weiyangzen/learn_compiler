# Research: sources/bpf-next/tools/objtool/include/objtool/builtin.h

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/builtin.h`
- Purpose: Shared declarations for objtool command-line entrypoints and runtime options.
- Important symbols: `struct opts`, global `opts`, `cmd_parse_options()`, `objtool_run()`, `make_backup()`, `cmd_klp()`.
- Dependencies: `subcmd/parse-options.h` for option types.
- Integration role: Centralizes feature flags consumed throughout `check.c`, `elf.c`, and disassembly paths.
- Risks: `struct opts` is global mutable state, so feature interactions are process-wide and order-sensitive.
- Study notes: The option set maps closely onto validation/emission phases in `check()`.
