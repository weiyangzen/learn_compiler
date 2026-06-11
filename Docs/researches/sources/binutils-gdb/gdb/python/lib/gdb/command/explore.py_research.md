# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/explore.py

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/explore.py`
Purpose: interactive Python implementation of GDB’s `explore` command family for browsing values and types.

Important symbols/configuration: dispatcher `Explorer` with `type_code_to_explorer_map`; explorer classes for scalar, pointer, reference, array, compound, and typedef types; `ExploreUtils` parses expressions/types; command classes `ExploreCommand`, `ExploreValueCommand`, `ExploreTypeCommand`; environment initialized by `Explorer.init_env()` at import time.

Dependencies/integration: uses `gdb.Value`, `gdb.Type`, type codes, `parse_and_eval`, `lookup_type`, and `gdb.Command`. It is user-interactive, relying on `input()`/`print()` loops rather than structured UI output.

Risks: command behavior is synchronous and prompt-driven, which may be awkward in non-interactive frontends; value/type deduction is heuristic; array/pointer exploration can hit invalid memory and loops until user stops; type coverage is limited to mapped `TYPE_CODE_*` handlers.

Study notes: `Explorer.guard_expr` is important for building safe derived expressions. Compound exploration distinguishes scalar fields from recursively explorable fields.
