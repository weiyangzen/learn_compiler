# Research: sources/binutils-gdb/gdb/make-target-delegates.py

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/make-target-delegates.py`
- Purpose: code generator that scans `target.h` and emits `target-delegates-gen.c` with `target_ops` delegators plus `dummy_target` defaults and `debug_target` wrappers.
- Important symbols/config: regexes `TRIGGER`, `ENDER`, `METHOD`, `ARGTYPES`, `TARGET_DEFAULT_PART`, `TARGET_DEBUG_PRINTER`; `Entry` stores parsed signature/default metadata; `scan_target_h`, `parse_argtypes`, `write_delegator`, `write_tdefault`, `write_debugmethod`, `print_class`.
- Core logic: reads `struct target_ops`, strips comments/whitespace, parses `virtual ... TARGET_DEFAULT_* (...)` methods, then emits override declarations and method bodies based on default style (`FUNC`, `RETURN`, `NORETURN`, `IGNORE`).
- Dependencies: local `gdbcopyright`; assumes execution from the directory containing `target.h`; uses Python `re` and typing helpers only.
- Integration role: build-time/source-maintenance tooling to keep generated delegate boilerplate aligned with `target_ops` interface evolution.
- Risks: parsing is regex-based and intentionally narrow; unusual signatures, comments, or formatting in `target.h` can break generation; generator assumes the struct layout and `TARGET_DEFAULT_*` convention remain stable.
- Study notes: the debug-wrapper path is especially informative because it shows how argument printers are derived from types via `munge_type` and `TARGET_DEBUG_PRINTER`.
