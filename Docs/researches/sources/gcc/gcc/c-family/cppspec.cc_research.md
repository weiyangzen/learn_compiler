# Research: sources/gcc/gcc/c-family/cppspec.cc

## Purpose
This file customizes GCC-driver behavior for the installed `cpp` executable. It preprocesses driver options so `cpp` behaves like a dedicated preprocessor rather than a general compiler driver.

## Important APIs/Data Structures
- `known_suffixes[]`: recognized source suffixes that should already imply sensible input language selection.
- `lang_specific_driver(...)`: rewrites the decoded option vector before the generic driver runs.
- `lang_specific_pre_link()`: stubbed to return success because linking is irrelevant for `cpp`.
- `lang_specific_extra_outfiles`: set to `0`.

## Control Flow
- `lang_specific_driver` performs a first pass over decoded options to:
  - forbid `-S` and `-c`
  - notice explicit `-E`
  - detect input files and whether stdin must be synthesized
  - identify cases needing `-x c` or `-x assembler-with-cpp`
  - treat a second input file as the output file position
- If rewrites are needed, it allocates a new option array and inserts generated options such as `-E`, `-x`, `-o`, or `-` for stdin.
- Unknown suffixes default to C, except `.s`, which is treated as assembler-with-cpp so `__ASSEMBLER__` is defined.

## Dependencies
- Driver/option machinery: `gcc.h`, `opts.h`
- `opt-suggestions.h` and standard GCC front-end headers
- Uses `struct cl_decoded_option`, `generate_option`, and `generate_option_input_file`

## Integration Points
- Runs before the main GCC driver proper when the executable is acting as `cpp`.
- Sets external `is_cpp_driver = 1`, which informs downstream driver logic.

## Risks
- The logic is positional and assumes at most one true input plus one output placeholder; unusual argv patterns may be fragile.
- Suffix-based language fixups are intentionally heuristic and stop once the user explicitly supplies `-x`.

## Test/Build Signals
- Build signal is successful compilation with the driver option APIs.
- Functional signals come from driver tests covering rejected `-S`/`-c`, implicit `-E`, stdin insertion, `.s` handling, and unknown-suffix coercion to C.
