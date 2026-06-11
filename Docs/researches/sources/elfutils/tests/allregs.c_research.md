# Research: sources/elfutils/tests/allregs.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/allregs.c`
- Purpose: prints all backend-known register names/types or resolves specific register numbers supplied on the command line.
- Important symbols: `first_module` selects the first real module; `one_register` collects register metadata; `compare` sorts integer registers first, then by set/name; `match_register` prints one requested register.
- Dependencies: `dwfl_module_register_names`, backend register metadata, `known-dwarf.h` encoding-name tables.
- Integration role: backend/architecture test for register naming tables exposed through DWFL.
- Risks: uses `atoi` without validation; assumes register numbers are dense enough for realloc-by-index; output ordering is partly policy-driven (`integer` set forced first).
- Study notes: this exercises backend metadata, not unwind state; failures here often point to per-architecture backend tables.
