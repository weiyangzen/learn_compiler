# Research: sources/binutils-gdb/gdb/extract-store-integer.c

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/extract-store-integer.c`
Purpose: low-level integer/pointer byte conversion utilities for target data, with self-tests. It extracts signed/unsigned integers from target-endian byte arrays, stores integers back into byte arrays, converts typed pointers via `gdbarch`, and copies integers across size changes with truncation/extension.

Important symbols/configuration: templated `extract_integer<T>`, explicit instantiations for `LONGEST` and `ULONGEST`, `extract_typed_address`, templated `store_integer`, `store_typed_address`, and `copy_integer_to_size`. Self-tests cover `copy_integer_to_size` and representation validation in `extract_integer`.

Dependencies/integration: depends on `gdbarch` for pointer representation, `gdbtypes`, array views, and the selftest framework. This code is ABI-relevant because it embodies endianness, sign-extension, and pointer marshalling rules used across debugger-target boundaries.

Risks: integer width/representation checks are strict; oversized buffers are only accepted when all truncated high bytes are consistent sign/zero extension. The little-endian oversized-buffer loop uses reverse indexing and deserves care in future edits. Any bug here will silently corrupt value decoding or memory writes.

Study notes: the core distinction is between generic integer byte packing/unpacking and architecture-defined pointer conversion. The self-tests are valuable because they document intended behavior for truncation and sign extension across endian modes.
