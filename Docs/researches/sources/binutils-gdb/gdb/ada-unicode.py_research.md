# Research: sources/binutils-gdb/gdb/ada-unicode.py

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/ada-unicode.py`
Purpose: build-time generator for `ada-casefold.h`, producing compact Unicode case-folding ranges for Ada name handling.

Important symbols/configuration:
- `Range` stores `[start, end]` plus upper/lower deltas.
- `process_codepoint` groups contiguous code points with identical case-fold deltas.
- Skips multi-character folds and uncased points; explicitly calls out `U+00DF`/eszett as unsupported by the simple delta scheme.

Dependencies/integration:
- Uses Python `str.lower`/`str.upper` as the Unicode data source.
- Uses `gdbcopyright` to emit a standard GDB header comment.
- Output is plain table entries intended for a generated header, not a standalone artifact.

Risks:
- Iterates `range(0, 0x10FFFF)`, which excludes `0x10FFFF` itself.
- Correctness depends on the host Python Unicode database version; generated tables can vary across Python versions if Unicode data changes.
- Multi-character folds are intentionally unsupported, so full Unicode case-folding semantics are not represented.

Study notes:
- The generator optimizes for simple run-length-style delta compression, not complete Unicode folding fidelity.
- If Ada identifier matching bugs arise around non-ASCII case behavior, this script is part of the pipeline to inspect.
