# Research: sources/binutils-gdb/gdb/gmp-utils.h

Source group: `group-000312-b6eb4dd60fbd`
Grouped report: `Docs/researches/groups/group-000312-b6eb4dd60fbd_research.md`

## `sources/binutils-gdb/gdb/gmp-utils.h`
- Purpose: RAII C++ wrappers around GMP integer/rational/float types adapted to GDB conventions.
- Important symbols/configuration: `gmp_string_printf`; `gdb_mpz` with constructors, integral template import/export, arithmetic/bitwise ops, `read`, `write`, `truncate`, `mask`, `pow`; `gdb_mpq` with exact rational ops and fixed-point conversion helpers; `gdb_mpf` as a thin floating wrapper; templates `gdb_mpz::set`, `as_integer`, `as_integer_truncate`.
- Dependencies: `<gmp.h>`, `<stdio.h>`, `<stdarg.h>`, `gdbsupport/traits.h`, `gdb::array_view`, GDB byte/endian types from including context.
- Integration role: provides a safe, copyable interface for exact arithmetic in type/value code, especially fixed-point and large integer paths, without exposing raw `mpz_t`/`mpq_t` lifetimes everywhere.
- Risks: template conversions depend on native object representation and explicit sign correction; `gdb_mpf` is intentionally limited compared with MPFR; operators are convenient but can obscure expensive big-number copies.
- Study notes: start with `gdb_mpz::read/write/export_bits`; then `gdb_mpq::read_fixed_point/write_fixed_point`; note that `gdbtypes.h` uses `gdb_mpq` in `fixed_point_type_info`.
