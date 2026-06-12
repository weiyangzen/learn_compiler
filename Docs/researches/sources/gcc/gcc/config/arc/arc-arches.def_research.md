# Research: sources/gcc/gcc/config/arc/arc-arches.def

## Purpose
This `.def` file is the canonical list of ARC base architectures. It declares, in data form, which feature bits each architecture permits and which of those features are enabled by default.

## Important APIs/Data Structures
- Uses the `ARC_ARCH(NAME, ARCH, FLAGS, DFLAGS)` X-macro contract.
- Entries cover `arcem`, `archs`, `arc6xx`, and `arc700`.
- `FLAGS` describe the full allowed hardware-facility mask for a base architecture.
- `DFLAGS` describe the default subset that should be turned on when the architecture is selected without explicit fine-grained overrides.

## Control Flow
- The file has no executable logic by itself.
- It is included by `arc-arch.h` under different macro definitions to generate `enum base_architecture` values and populate the `arc_arch_types[]` table.
- Other ARC option-selection code later consumes the generated tables to validate command-line requests.

## Dependencies
- Feature bits referenced here come from `arc-options.def`.
- Consumers depend on the `ARC_ARCH` macro being defined before inclusion.

## Integration Points
- Works as the source of truth for legal architecture-wide feature combinations.
- CPU definitions in `arc-cpus.def` reference these architecture classes, so the two tables must stay consistent.
- Machine descriptions and option validation logic indirectly depend on these masks being accurate.

## Risks
- A wrong `FLAGS` mask can either reject valid user options or silently allow impossible hardware combinations.
- A wrong `DFLAGS` mask changes default code generation for an entire architecture family.
- Because this is a pure data include, errors are often discovered late through backend behavior rather than immediate type errors.

## Test/Build Signals
- Targeted `-march=` option tests are the main signal that architecture masks and defaults are behaving correctly.
- Successful regeneration and backend compilation after updates is necessary, but not sufficient, because semantic errors in masks can still compile cleanly.
