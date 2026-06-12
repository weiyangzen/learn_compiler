# Research: sources/gcc/gcc/config/loongarch/loongarch-def.h

## Purpose
This header defines the canonical enum codes, small structs, macros, and global table declarations used to represent LoongArch ISA, ABI, CPU preset, code model, and tuning state across the port. It is the shared schema for option handling and target property lookup.

## Important APIs/data structures
- Enum/code groups for:
  - ISA bases (`ISA_BASE_*`)
  - ISA extensions (`ISA_EXT_*`)
  - ABI bases and extensions
  - code models (`CMODEL_*`)
  - explicit reloc modes
  - architecture presets (`ARCH_*`)
  - tuning presets (`TUNE_*`)
  - TLS dialects
- Helper ABI macros such as `ABI_ILP32_P`, `ABI_LP64_P`, `ABI_FPU64_P`, `ABI_FPU32_P`, and `ABI_NOFPU_P`.
- `struct loongarch_isa`: internal ISA tuple with `base`, `fpu`, `simd`, `evolution`, and `evolution_set`, plus fluent mutator helpers.
- `struct loongarch_abi`: ABI base/ext pair.
- `struct loongarch_target`: aggregate target configuration containing ISA, ABI, architecture, tuning, code model, and TLS dialect.
- Declarations for all global property tables defined in `loongarch-def.cc`.
- `M_OPT_UNSET` and `M_OPT_ABSENT(...)`: common sentinels used by option handling.

## Control flow
As a header, this file primarily defines data contracts rather than runtime flow. The most behavior-like pieces are the small fluent mutator methods in `loongarch_isa`, which are used to construct preset values declaratively in static initializers. The macros for ABI classification drive conditional logic elsewhere in option parsing and frontend/backend predicates.

## Dependencies
- Uses `loongarch-def-array.h` for table declarations.
- Includes `loongarch-tune.h` for tuning-structure types referenced by global tables.
- Uses `<stdint.h>` in non-libgcc/non-runtime builds because `loongarch_isa` stores evolution state in `int64_t`.

## Integration points
- Shared by driver code, frontend macro generation, native CPU probing, backend cost/tuning logic, and any option processing code that reasons about architecture legality.
- Declares the global tables that translate enum codes into strings and machine-property structures.
- Encodes the shape of `la_target` and related target-state values used throughout the LoongArch port.

## Risks
- This header is the enum ABI for the LoongArch port. Reordering values or changing counts without synchronized table updates in `loongarch-def.cc` and other users would corrupt behavior broadly.
- `loongarch_isa.evolution` and `evolution_set` use raw bitmasks; feature meaning is defined elsewhere, so mismatched masks can be hard to audit.
- The fluent setters on `loongarch_isa` return by value, matching the table-builder style but making accidental temporary misuse easier than a more explicit builder type would.

## Test/build signals
- Compilation of multiple LoongArch source files against this header is the first consistency signal because many globals and enums must align.
- Semantic tests for option normalization, macro emission, ABI legality, and native probing all indirectly verify the enum definitions and struct layout declared here.
