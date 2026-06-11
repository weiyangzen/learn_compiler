# Research: sources/binutils-gdb/gdb/solib-dsbt.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-dsbt.h`
- Purpose: public constructor declaration for DSBT solib support.
- Exposes `make_dsbt_solib_ops`.
- Depends on `solib.h`.
- Integration role: allows TI C6X/DSBT target code to install this specialized `solib_ops`.
- Study note: no public helpers are exported, so all DSBT ABI decoding is intentionally private to the implementation file.
