# Research: sources/binutils-gdb/gdb/unittests/gmp-utils-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/gmp-utils-selftests.c`
- Purpose: broad self-test coverage for GMP-backed numeric wrappers `gdb_mpz` and `gdb_mpq`, including integer conversion, overflow handling, endian-aware read/write, and fixed-point scaling.
- Important symbols: `gdb_mpz_as_integer`, `check_as_integer_raises_out_of_range_error`, `store_and_read_back`, `write_and_extract`, `read_fp_test`, `write_fp_test`.
- Dependencies: `gmp-utils.h`, `extract-store-integer.h`, BFD endianness constants, `alloca`, `pow` from `<math.h>`, GDB exception model.
- Integration role: validates binary interchange behavior central to reading/writing target values and fixed-point formats, not just arithmetic correctness.
- Risks/study notes: uses floating-point `pow` to derive loop bounds for small exhaustive cases; fixed-point write tests read back with `extract_unsigned_integer`, so signed encodings are indirectly verified through bit patterns rather than high-level numeric APIs.
