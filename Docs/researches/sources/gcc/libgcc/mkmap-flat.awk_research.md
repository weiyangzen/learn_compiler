# Research: sources/gcc/libgcc/mkmap-flat.awk

## Purpose
Transforms symbol information into a flat export list or PE/COFF `.def` file for `libgcc` shared-library builds. It filters actual defined symbols through a simplified version-script language.

## Important APIs/data structures
- AWK state machine with `state == "nm"` or `state == "ver"`.
- Associative arrays `def[]` and `export[]`.
- Options via `-v leading_underscore=1` and `-v pe_dll=...`.

## Control flow
The script first consumes `nm` output, recording defined symbols and ignoring undefined ones until it sees `%%`. It then parses a simplified version-script syntax, tracking `%exclude` blocks and effective export decisions. In `END`, it optionally emits `LIBRARY`/`EXPORTS` for PE output and prints only symbols that are both requested for export and actually defined.

## Dependencies
- AWK runtime.
- Input contract: concatenated `nm` output followed by `%%` and simplified version-script contents.

## Integration points
- Used by shared-library build rules to derive export surfaces.
- Cooperates with version scripts but flattens them to a symbol list instead of full ELF version map syntax.

## Risks
- Depends on input format stability.
- Last-seen export/exclude decisions win, so script ordering matters.
- PE underscore handling is platform-sensitive.

## Test/build signals
- Build signal is correct generation of symbol lists accepted by the target linker flow.
- Runtime signal is indirect: the resulting shared library exports the intended symbols and no unresolved-only names.
