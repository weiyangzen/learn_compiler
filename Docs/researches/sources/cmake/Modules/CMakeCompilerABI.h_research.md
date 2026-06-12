# Research: sources/cmake/Modules/CMakeCompilerABI.h

## Purpose
`CMakeCompilerABI.h` encodes ABI and architecture facts into string and array objects embedded in probe binaries. `CMakeDetermineCompilerABI.cmake` later scans those artifacts for `INFO:` markers.

## Important APIs/Data Structures
- Defines `info_sizeof_dptr`, `info_byte_order_big_endian`, and `info_byte_order_little_endian`.
- Conditionally defines `ABI_ID` for selected ABI families, such as ELF, ELF ARM, and ELF X32.
- Contains a large preprocessor matrix for `ARCHITECTURE_ID` spanning Apple ARM variants, MSVC ARM64EC, x86/x86_64, MIPS, RISC-V, PowerPC, WebAssembly, and more.
- Builds `info_abi` and `info_arch` string pointers when those ids are known.

## Control Flow
- Pure preprocessor control flow: architecture and ABI are chosen based on predefined compiler macros.
- The header intentionally constructs output strings in pieces so source scanning does not accidentally match them and so compilers emit static data instead of synthesized stores.

## Dependencies
- No includes of its own.
- Consumed by C and C++ ABI probe sources and mirrored by related Fortran/internal architecture parsing logic, as noted in comments.

## Integration Points
- Central to CMake's ABI detection path for native languages.
- Must stay in sync with help text and parser logic referenced in comments.

## Risks
- Architecture coverage is macro- and vendor-specific; omissions or stale macro assumptions directly degrade compiler identification quality.
- The file has cross-module synchronization requirements documented in comments, increasing maintenance risk.

## Test/Build Signals
- Success is indirect: probe binaries compiled against this header should yield parseable `INFO:` strings and correct architecture ids.
- Any regression tends to surface as wrong pointer-size, byte-order, ABI, or architecture detection during toolchain enablement.
