# Research: sources/binutils-gdb/gdb/check-gdbarch.py

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/check-gdbarch.py`
- Purpose: repository maintenance script that scans GDB source for `gdbarch_*` accessor/setter usage and reports components that are never set or never called.
- Important symbols/configuration:
  - Imports `gdbarch_components` for side effects that populate `gdbarch_types.components`.
  - Builds `defined_names`, `set_names`, `called_names` from component metadata plus lexer token scans.
  - `find_local_files` and `glob.glob("*/*.[ch]")` define scan scope.
  - Regex `^(set_)?gdbarch_([a-zA-Z0-9_]+)$` classifies identifiers.
- Dependencies: Python `glob/re/sys`, `tqdm`, `pygments`, and local `gdbarch_*` Python modules.
- Integration role: static-analysis helper for architecture hook hygiene, likely used manually by maintainers from the `gdb` source dir.
- Risks:
  - Token-based scanning over all names is heuristic; it may miss generated/indirect uses or misclassify names that merely match the regex.
  - Assumes current working directory is `gdb` srcdir and exits otherwise.
- Study notes: `predicate` components are treated as both defined and set via synthesized `<name>_p`, which matters when interpreting reports.
