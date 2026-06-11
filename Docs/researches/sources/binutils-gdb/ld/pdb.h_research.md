# Research: sources/binutils-gdb/ld/pdb.h

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

## `sources/binutils-gdb/ld/pdb.h`
Defines the ABI surface for the PDB writer: CodeView type/symbol constants, PDB stream constants, and packed on-disk structs used directly by `pdb.c` for parsing and serialization.

Important content:
- CodeView record IDs: `LF_*`, `S_*`, `DEBUG_S_*`.
- Stream/version constants: `PDB_STREAM_VERSION_VC70`, `PDB_STREAM_VERSION_VC140`, `TPI_STREAM_VERSION_80`, `DBI_STREAM_VERSION_70`, `CV_SIGNATURE_C13`.
- Hash/bucket constants: `TPI_FIRST_INDEX`, `NUM_TPI_HASH_BUCKETS`, `NUM_GLOBALS_HASH_BUCKETS`.
- Packed layout definitions for PDB headers, TPI/DBI/publics metadata, CodeView type records (`lf_*`) and symbol records (`datasym`, `procsym`, `pubsym`, etc.).

Dependencies are intentionally low-level: `sysdep.h`, `bfd.h`, and standard type headers. The file relies on `ATTRIBUTE_PACKED` to preserve Microsoft binary layouts.

Integration role: this header is effectively the schema for `pdb.c`. The implementation reads and writes these structs in-place with `bfd_getl*`/`bfd_putl*`, so field order and packing are binary-tooling-critical.

Risks:
- Any packing, field-size, or endianness mismatch breaks PDB interoperability.
- The header mirrors external formats by value, so drift from Microsoft/LLVM conventions is a compatibility risk.
- Many flexible-array structs are parsed from raw buffers; callers must validate lengths carefully.

Study notes: treat this as the reference map while reading `pdb.c`; the names align closely with Microsoft `cvinfo.h`/`dbi.h`/`gsi.h` terminology.
