# Research: sources/gcc/gcc/rust/util/rust-abi.h

## Purpose
This header declares the Rust frontend’s compact ABI enum and the conversion functions used to map between Rust ABI strings and internal enum values.

## Important APIs/data structures
- `enum ABI { UNKNOWN, RUST, INTRINSIC, C, CDECL, STDCALL, FASTCALL, WIN_64, SYSV64 };`
- `get_abi_from_string(const std::string &)`.
- `get_string_from_abi(Rust::ABI)`.

## Control flow
- The header itself contains no executable logic.
- It defines the central enum contract that `rust-abi.cc` implements and downstream code switches on.

## Dependencies
- Includes `rust-system.h` for `std::string` and common frontend definitions.

## Integration points
- Used by parser, attribute, and code-generation code that needs a target-independent internal ABI representation.
- The presence of `INTRINSIC`, `WIN_64`, and `SYSV64` shows that the enum spans both language-level and target calling convention concerns.

## Risks
- The enum is not namespaced as `enum class`, so values are plain enumerators within `Rust`; accidental implicit conversions are possible.
- Any new ABI support requires synchronized updates to both the enum and the conversion implementation.

## Test/build signals
- This is a pure declaration header with no embedded test scaffolding.
- Breakage here would typically show up as compile errors in switch statements or link errors if declarations and definitions diverge.
