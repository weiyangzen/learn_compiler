# Research: sources/binutils-gdb/gold/int_encoding.h

Source group: `group-000435-e993c860d3ff`
Grouped report: `Docs/researches/groups/group-000435-e993c860d3ff_research.md`

## `sources/binutils-gdb/gold/int_encoding.h`
- Purpose: declares inline/public helpers for LEB128 and target-endian unaligned integer reads/writes.
- Important symbols/configuration:
  - `read_unsigned_LEB_128` and `read_signed_LEB_128` provide single-byte fast paths and delegate multi-byte work to `_x` functions in `int_encoding.cc`.
  - `write_unsigned_LEB_128` and `get_length_as_unsigned_LEB_128` are the public write/size APIs.
  - `insert_into_vector<valsize>` serializes an unaligned integer using target endianness from `parameters->target()`.
  - `read_from_pointer<valsize>` has three overloads for `const unsigned char*`, `unsigned char**`, and `const unsigned char**`, with pointer-advancing variants.
- Dependencies visible here: `elfcpp.h` for typed swap helpers, `target.h`, and global `parameters.h` for runtime endianness selection.
- Integration role:
  - Provides a small encoding utility layer for places that need portable byte-level serialization without assuming alignment.
  - Endianness is target-driven at runtime, so the same helpers can support multiple ELF targets within gold’s framework.
- Risks:
  - The unaligned integer helpers depend on global target state; misuse before target initialization would be dangerous.
  - Like the `.cc` file, these APIs assume caller-managed bounds and valid pointers.
- Study notes:
  - This header mixes two concerns: LEB128 variable-length coding and fixed-width unaligned integer access.
  - The runtime-endianness choice is notable: unlike many templated ELF helpers elsewhere, these functions are not compile-time-specialized by size/endian.
