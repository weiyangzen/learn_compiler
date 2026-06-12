# Research: sources/gcc/gcc/config/csky/csky_opts.h

## Purpose
Defines the core target option enums for GCC's C-SKY backend. The header turns declarative entries from `csky_cores.def` into stable enum values that other C-SKY code can use for processor, base architecture, FPU, and float ABI selection.

## Important APIs/Data Structures
- `enum csky_processor_type`: expands `CSKY_CORE(...)` rows into `TARGET_CPU_*` identifiers plus `TARGET_CPU_csky_none`.
- `enum csky_base_architecture`: expands `CSKY_ARCH(...)` rows into `CSKY_BASE_ARCH_*` identifiers plus `CSKY_BASE_ARCH_NONE`.
- `enum csky_fpu_type`: expands `CSKY_FPU(...)` rows into `TARGET_FPU_*` identifiers plus `TARGET_FPU_auto`.
- `enum float_abi_type`: explicit soft/softfp/hard ABI classification.
- Helper macros `CSKY_TARGET_CORE_GET`, `CSKY_TARGET_ARCH_GET`, and `CSKY_TARGET_FPU_GET` perform token pasting for generated enum names.

## Control Flow
There is no runtime control flow. The file is a compile-time expansion point: include guards protect repeated inclusion, then macro redefinitions around `#include "csky_cores.def"` generate the enum members.

## Dependencies
- `csky_cores.def` is the real data source for cores, architectures, and FPUs.
- Callers must include this header after the preprocessor environment is ready for the `.def`-file expansion style used throughout GCC backends.

## Integration Points
- Backend option parsing and machine description code can store target selections in these enums instead of stringly typed identifiers.
- The token-pasting macros let other files map symbolic names from tables or macros to the generated enum constants.

## Risks
- The header assumes `csky_cores.def` supplies matching `CSKY_CORE`, `CSKY_ARCH`, and `CSKY_FPU` rows; malformed entries would break enum generation at compile time.
- Enum ordering is implicitly derived from the `.def` file, so reordering that file can affect serialized assumptions or switch statements elsewhere in the backend.

## Test/Build Signals
- No standalone tests or logic live here; correctness is mostly a build signal.
- Compile failures in C-SKY target files are the main indicator of enum/macro drift between this header and `csky_cores.def`.
