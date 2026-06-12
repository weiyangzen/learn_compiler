# Research: sources/gcc/gcc/config/arc/genoptions.awk

## Purpose
`genoptions.awk` generates an enum-description snippet for the ARC `-mcpu=` option by scanning `arc-cpu.def` and emitting one `EnumValue` entry per CPU.

## Important APIs/data structures
- The script is an AWK filter that tracks CPU names in `cores[]`.
- It emits a GCC option-table fragment beginning with:
  `Enum`
  `Name(processor_type) Type(enum processor_type)`
  followed by `EnumValue` records like `String(cpu) Value(PROCESSOR_cpu)`.
- Comment-copy logic mirrors `genmultilib.awk`, except the copied header is rewritten from `#` to `;` for the option-file format.

## Control flow
- `BEGIN` initializes parser state.
- Leading comment lines are copied into the generated output header until the first blank line.
- Each `ARC_CPU` line appends its CPU name to `cores[]`.
- The `END` block emits the final `Enum` declaration and one `EnumValue` stanza per collected CPU when `FORMAT == "Makefile"`.

## Dependencies
- Depends on the token layout of `arc-cpu.def`.
- Assumes GCC's option-definition consumer understands the emitted `Enum` and `EnumValue` syntax.
- Coupled to the `processor_type` enum naming convention `PROCESSOR_<cpu>`.

## Integration points
- Converts ARC CPU definition data into option metadata used by GCC command-line parsing.
- Complements `genmultilib.awk`: one script creates multilib build metadata, while this one creates option-enum metadata from the same `arc-cpu.def` source.

## Risks
- The `FORMAT == "Makefile"` guard is a historical naming quirk; if the caller changes `FORMAT` conventions, the script would silently produce nothing.
- Any rename of the `PROCESSOR_` enum convention or `arc-cpu.def` syntax must be reflected here.

## Test/build signals
- Successful generation and downstream parsing of the emitted enum fragment are the main build signals.
- Toolchain option tests should confirm that every CPU listed in `arc-cpu.def` is accepted by `-mcpu=` and maps to the expected `PROCESSOR_*` value.
