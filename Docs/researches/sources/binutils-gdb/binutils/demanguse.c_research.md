# Research: sources/binutils-gdb/binutils/demanguse.c

Source group: `group-000156-b6b63285201c`
Grouped report: `Docs/researches/groups/group-000156-b6b63285201c_research.md`

## `sources/binutils-gdb/binutils/demanguse.c`

- Purpose: shared helper to print the list of supported demangling styles in a wrapped, human-readable format.
- Important symbols:
  - `display_demangler_styles(FILE *stream, const char *msg)`: prints `msg` and all `libiberty_demanglers[*].demangling_style_name` entries, wrapping near 75 columns and aligning continuation lines using leading spaces from `msg`.
- Dependencies:
  - `demangle.h` for `libiberty_demanglers`.
  - Standard `stdio.h`/`string.h`.
  - Declared by `demanguse.h`.
- Integration role:
  - Small reusable UI helper for multiple binutils frontends that expose `--format` or style-list help text.
- Risks:
  - Formatting width is hardcoded and simplistic; long style names or messages could wrap awkwardly.
- Study notes:
  - This is presentation-only; actual demangling behavior remains in libiberty.
