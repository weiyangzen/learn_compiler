# Research: sources/gcc/gcc/config/flat.h

## Purpose
Introduces the `OBJECT_FORMAT_FLAT` marker for targets that support flat executables in addition to ELF output.

## Important APIs/Data Structures
- `OBJECT_FORMAT_FLAT` is the only substantive macro.
- The comment states it layers "on top of `OBJECT_FORMAT_ELF`".

## Control Flow
No runtime flow exists. The presence of the macro influences conditional compilation and target feature selection elsewhere in GCC and target libraries.

## Dependencies
- Intended to be combined with an existing `OBJECT_FORMAT_ELF` configuration.
- Consumed by target-specific code that distinguishes ELF-only from ELF+flat-capable targets.

## Integration Points
- Included by targets whose linker/output ecosystem supports both formats.
- Serves as a simple capability flag rather than a full target definition.

## Risks
- Minimal file, but capability flags can become misleading if downstream code assumes more flat-format support than the target actually implements.

## Test/Build Signals
- Main signal is successful conditional compilation of targets that include it.
- Validation would come from output-format selection tests in those targets rather than from this header alone.
