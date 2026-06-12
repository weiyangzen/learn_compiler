# Research: sources/gcc/gcc/config/riscv/riscv-profiles.def

## Purpose
This file declares named RISC-V architectural profiles and their canonical `-march` strings. It provides a compact mapping from profile names such as `rva23u64` to the mandatory extension set GCC should treat as the profile’s architecture.

## Important APIs/Data Structures
- `RISCV_PROFILE(PROFILE_NAME, ARCH)` entries for:
  - `rvi20u64`, `rvi20u32`
  - `rva20u64`
  - `rva22u64`
  - `rva23u64`, `rva23s64`
  - `rvb23u64`, `rvb23s64`
- The `ARCH` strings encode mandatory extensions inline, including privilege-related extensions for the `S` profiles.

## Control Flow
There is no runtime control flow. The includer defines `RISCV_PROFILE` and turns each entry into whatever profile lookup structure the target needs. The comments carry semantic meaning by documenting the mandatory extension set summarized by the architecture string.

## Dependencies
The file depends on the includer to interpret `RISCV_PROFILE` and on the extension names in the architecture strings matching the master extension registry from `riscv-ext.def`.

## Integration Points
- Provides canonical profile names for target parsing and default architecture expansion.
- Reuses the same extension vocabulary that appears in the core and extension definition files.

## Risks
The long architecture strings are dense and easy to mistype. Because profiles are standards-facing names, any mismatch between the comment and the actual string is a user-visible semantic bug. This file also implicitly tracks evolving RISC-V profile definitions, so it is sensitive to spec churn.

## Test/Build Signals
There are no local selftests. Regressions would show up as profile parsing failures, wrong mandatory-extension expansion, or mismatches between documented and actual behavior under profile-based target tests.
