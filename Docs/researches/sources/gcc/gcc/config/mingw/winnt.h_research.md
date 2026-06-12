# Research: sources/gcc/gcc/config/mingw/winnt.h

## Purpose
This header declares the host-side MinGW/Windows target hooks implemented in `winnt.cc`.

## Important APIs/Data Structures
- Declares attribute handlers such as `aarch64_handle_ms_abi_attribute` and `mingw_handle_selectany_attribute`.
- Declares assembly/section hooks including `mingw_pe_asm_named_section`, `mingw_pe_declare_type`, `mingw_pe_encode_section_info`, `mingw_pe_section_type_flags`, `mingw_pe_select_section`, and `mingw_pe_unique_section`.
- Declares bookkeeping/output helpers such as `mingw_pe_file_end`, `mingw_pe_maybe_record_exported_symbol`, `mingw_pe_record_stub`, `mingw_pe_asm_lto_start`, and `mingw_pe_asm_lto_end`.
- Declares `mingw_pe_valid_dllimport_attribute_p`.

## Control Flow
The header is purely declarative. Backend files include it to call MinGW-specific hooks during parsing, varasm, and final assembly emission.

## Dependencies
- Depends on GCC host compiler types like `tree`, `rtx`, and `section`.
- Guarded by `USED_FOR_TARGET` to keep the interface on the compiler side.

## Integration Points
- Forms the interface contract between generic GCC backend code and the MinGW Windows implementation in `winnt.cc`.

## Risks
- Signature mismatches between declarations here and definitions in `winnt.cc` would cause target build failures.
- The header centralizes many hooks from different phases, so stale declarations can block broad portions of the target.

## Test/Build Signals
The main signal is clean compilation and linkage of MinGW backend objects that include and use these declarations.
