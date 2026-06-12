# Research: sources/gcc/gcc/ada/xspack.py

## Purpose
This script generates Ada package bodies/specs `s-pack*.ads` and `s-pack*.adb` from template files, covering non-power-of-two bit widths from 1 to 127.

## Important APIs/data structures
- `read_template(part)` loads template lines from `s-pack.ad%c.tmpl`.
- `output(pkg, bits, part)` expands placeholders and writes one generated file.
- Global `tmpl` caches template contents for parts `s` and `b`.

## Control flow
- The script loads both templates once, then iterates `bits` from 1 to 127.
- Power-of-two widths are skipped entirely.
- Output naming uses zero-padded two-digit names up to 99 bits and width-3 formatting for 100+ bits.
- Template processing recognizes `@even`/`@/even` guards and substitutes `@`, `@@`, and `@ @  ` patterns with width-specific text.

## Dependencies
- Uses only Python built-ins and local template files in the working directory.
- Assumes templates use the expected sentinel and placeholder conventions.

## Integration points
- This is a code-generation step for Ada runtime/compiler package variants related to packed sizes.
- Generated files likely become normal Ada build inputs; the script itself is not imported as a module.

## Risks
- The expression `bits / 10` relies on Python 2 integer-division behavior; under Python 3 it yields floats and would format incorrectly.
- The script writes files directly without context managers or explicit encoding control.
- Template directives are ad hoc, so malformed templates could silently produce broken Ada sources.

## Test/build signals
- The shebang is generic `python`, which reinforces the Python-version compatibility risk.
- Validation is indirect: generated Ada files must compile.
- No self-tests are present, so failures would surface during generation or subsequent Ada compilation.
