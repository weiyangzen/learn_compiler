# Research: sources/gcc/gcc/config/aarch64/biarchlp64.h

## Purpose
Selects LP64 as the default AArch64 ABI/data model for bi-arch builds.

## Important APIs/Data Structures
Defines `AARCH64_ABI_DEFAULT` as `AARCH64_ABI_LP64` and `TARGET_DATA_MODEL` as `1`.

## Control Flow
No runtime logic exists. The header contributes compile-time configuration and relies on being included before OS-specific overrides.

## Dependencies
Depends on GCC's AArch64 target configuration framework interpreting the ABI and data-model macros.

## Integration Points
Participates in construction of multilib/bi-arch toolchains where LP64 should be the default user-facing ABI. Other configuration headers and specs build on these definitions.

## Risks
The risk profile is the same as `biarchilp32.h`: inclusion order and consistency with multilib setup. A mismatch would skew default code generation and library selection.

## Test/Build Signals
Validation comes from target configure results, default ABI behavior in produced compilers, and multilib selection tests rather than from any runtime path inside this header.
