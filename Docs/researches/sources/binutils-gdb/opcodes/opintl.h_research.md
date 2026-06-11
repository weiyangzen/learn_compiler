# Research: sources/binutils-gdb/opcodes/opintl.h

Source group: `group-000571-f6d3713cca41`
Grouped report: `Docs/researches/groups/group-000571-f6d3713cca41_research.md`

## `sources/binutils-gdb/opcodes/opintl.h`
- Purpose: Local gettext wrapper for libopcodes so the library uses its own translation domain instead of inheriting the application’s domain.
- Important symbols/configuration:
  - Under `ENABLE_NLS`, `gettext` and `ngettext` are redefined to `dgettext(PACKAGE, ...)` / `dngettext(PACKAGE, ...)`.
  - `_` and `N_` convenience macros are defined for translated and marked strings.
  - Without NLS, all macros collapse to identity/no-op definitions.
- Dependencies:
  - `libintl.h` when NLS is enabled.
  - `PACKAGE` must be configured to the opcodes catalog name, per the comments.
- Integration role:
  - Shared header used across opcodes sources to keep diagnostic strings translatable while remaining library-safe.
- Risks:
  - Macro redefinitions can surprise callers if included in the wrong order or mixed with other gettext wrappers.
  - Correct behavior depends on build-system configuration of `PACKAGE` and `ENABLE_NLS`.
- Study notes:
  - This file is policy glue, not algorithmic code.
  - It explains why libopcodes cannot rely on the process-global current message catalog.
