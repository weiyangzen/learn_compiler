# Research: sources/gcc/gcc/config/mn10300/mn10300-opts.h

## Purpose

`mn10300-opts.h` centralizes the processor-family enumeration for the MN10300 backend. It gives the rest of the port a shared type for command-line CPU selection, tuning selection, and conditional feature checks.

## Important APIs and Data Structures

The entire file revolves around:

- `enum processor_type`

with the values:

- `PROCESSOR_MN10300`
- `PROCESSOR_AM33`
- `PROCESSOR_AM33_2`
- `PROCESSOR_AM34`

This enum is referenced by:

- `mn10300.h` for feature macros such as `TARGET_AM33`, `TARGET_AM33_2`, and `TARGET_AM34`
- `mn10300.cc` for `mn10300_tune_cpu`, option parsing, scheduler adjustments, and conditional register usage
- target defaults such as `PROCESSOR_DEFAULT` in both `mn10300.h` and `linux.h`

## Control Flow

The control flow is configuration-driven:

1. Command-line option handling populates processor-selection variables using this enum.
2. `mn10300_option_override` interprets user strings like `mn10300`, `am33`, `am33-2`, and `am34` into enum values.
3. The rest of the backend uses enum comparisons to enable or disable hardware features, register classes, FPU saves, LIW/SETLB optimizations, and scheduling heuristics.

## Dependencies

- Included from `mn10300.h` and used by `mn10300.cc`.
- Assumes the surrounding target-option machinery defines processor-selection variables such as `mn10300_processor` and tune strings.

## Integration Points

- Connects command-line option parsing to the backend feature macros.
- Determines defaults and tuning behavior across Linux and non-Linux MN10300 configurations.
- Influences scheduling, register availability, code generation, and assembler directives indirectly through the feature macros built on top of it.

## Risks

- The enum is small but foundational. Reordering or renaming values would silently change all `>= PROCESSOR_AM33` style feature tests.
- Several backend decisions use monotonic comparisons rather than explicit switch statements, so the ordering of enum values is semantically important.

## Test/Build Signals

- Build-time consistency is straightforward: missing enum names will break compilation quickly.
- Runtime validation should include `-mcpu`/`-mtune` option tests because many code paths branch on these values.
- Feature-sensitive tests for FPU availability, LIW bundling, AM34 scheduling quirks, and default processor selection are direct signals that this enum is wired correctly.
