# Research: sources/gcc/gcc/genenums.cc

## Purpose
`genenums.cc` generates the string tables corresponding to machine-description enums, defining `<enum>_strings[]` arrays that map enum values to their symbolic names.

## Important APIs/Data Structures
- `print_enum_type`: callback over `enum_type` entries; emits one `const char *const <name>_strings[]` definition.
- `noop_reader reader`: MD reader used only for loading enum metadata.
- MD structures: `enum_type`, `enum_value`.

## Control Flow
`main` sets `progname`, reads MD files through `noop_reader`, prints a short generated-file preamble and includes `config.h`, `system.h`, and `insn-constants.h`, then traverses all enum types. For each enum, `print_enum_type` writes an array initializer containing each enumerator's symbolic name in order. Finally it checks stdout for errors and returns.

## Dependencies
- `bconfig.h`, `system.h`, `coretypes.h`, `errors.h`, `statistics.h`, `vec.h`, `read-md.h`.
- Uses the same enum metadata populated for `genconstants.cc`.

## Integration Points
- Complements `genconstants.cc`, which declares `extern const char *const <enum>_strings[];`.
- Output is consumed by code that needs textual names for MD enum values, typically diagnostics or generated table support.

## Risks
- Ordering relies entirely on the MD reader's `enum_value` linked list; any change there changes the string table ABI.
- The file assumes enum names are valid identifier fragments for `<name>_strings`.
- No duplicate or consistency checks are performed here; invalid enum metadata would surface as duplicate symbols or downstream logic issues.

## Test/Build Signals
- Reader failure returns `FATAL_EXIT_CODE`.
- Successful output is a compilable C source file whose arrays match the enum declarations in `insn-constants.h`.
- stdout errors are explicitly checked before exit.
