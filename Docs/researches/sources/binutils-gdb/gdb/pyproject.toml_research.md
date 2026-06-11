# Research: sources/binutils-gdb/gdb/pyproject.toml

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/pyproject.toml`
Purpose: Python/Tcl tooling configuration for the `gdb/` subtree.

Important symbols/configuration: `black` includes `\.py(\.in)?$`; `pyright` strict mode; `isort` uses black profile; `tclint` excludes selected testsuite directories/files, ignores `line-length`, enables `exp`/`tcl`, and registers `expect` plus `testsuite/tclint-plugin.py`; `tclint.style` sets mixed indentation, 80-column policy, blank-line limits, namespace indentation, and brace spacing.

Dependencies/integration: drives repo-local formatting/lint/type-check behavior for Python and Tcl support code.

Risks/study notes: exclusions are policy-bearing; `strict` pyright means library Python code should stay annotation-clean if typed later, though these files currently rely mostly on dynamic APIs.
