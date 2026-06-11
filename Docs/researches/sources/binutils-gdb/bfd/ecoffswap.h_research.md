# Research: sources/binutils-gdb/bfd/ecoffswap.h

Source group: `group-000096-b858d8fd6761`
Grouped report: `Docs/researches/groups/group-000096-b858d8fd6761_research.md`

## `sources/binutils-gdb/bfd/ecoffswap.h`
- Purpose: header-instantiated swap layer for ECOFF symbolic/debug records; it generates static in/out converters parameterized by target word size and signedness.
- Important symbols/configuration: one of `ECOFF_32`, `ECOFF_64`, `ECOFF_SIGNED_32`, or `ECOFF_SIGNED_64` must be defined before inclusion, selecting `ECOFF_GET_OFF`/`ECOFF_PUT_OFF`; static converters cover `HDRR`, `FDR`, `PDR`, `SYMR`, `EXTR`, `RFDT`, `OPTR`, and `DNR`; `_bfd_ecoff_swap_tir_*` and `_bfd_ecoff_swap_rndx_*` are imported from `ecofflink.c` for shared aux-field packing logic.
- Dependencies: requires target-specific external struct definitions from the includer (`coff/mips.h` or `coff/alpha.h` per comment) and relies on BFD byte-order helpers plus many bitfield masks from ECOFF headers.
- Integration role: included by backend-specific ECOFF sources to materialize the `debug_swap` methods consumed everywhere else in `ecoff.c`/`ecofflink.c`; this is the byte-order/ABI boundary for all ECOFF debug metadata.
- Risks: executable code in a header makes correctness depend on exact include-time macro selection; most functions hand-pack bitfields and signed sentinel values, so target-layout mistakes would silently corrupt debug data; `TEST` memcmp checks are only meaningful in constrained host/target cases; `ecoff_swap_opt_out` writes `intern->value` into `o_offset` while `ecoff_swap_opt_in` reads `o_offset` into `intern->offset`, which is worth auditing.
- Study notes: `bfd_header_big_endian(abfd)` and target-size macros jointly control layout; 64-bit variants explicitly normalize `-1` sentinel fields for some members; this file is effectively a reusable template, not a normal declaration-only header.
