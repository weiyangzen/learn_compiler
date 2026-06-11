# Research: sources/bpf-next/drivers/infiniband/core/packer.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/packer.c`
Purpose: generic bit/byte packing and unpacking between in-memory C structs and wire-format buffers, driven by `struct ib_field` descriptor tables from `rdma/ib_pack.h`.

- Important symbols: `value_read()` and `value_write()` handle endian-aware scalar extraction/storage for 1/2/4/8-byte fields; `ib_pack()` and `ib_unpack()` are the exported descriptor-driven marshalling entry points.
- Encoding model: fields `<= 32` bits are merged into `__be32` words, `<= 64` bits into `__be64`, and larger fields are copied bytewise. `offset_words`, `offset_bits`, `size_bits`, `struct_offset_bytes`, and `struct_size_bytes` fully define layout.
- Dependencies: relies on Linux endian helpers, `memcpy`/`memset`, and callers providing correct descriptor tables. This file is directly used by SA code for Path/Service/ClassPortInfo record layouts.
- Integration role: foundational ABI/wire-format helper for SA MAD payloads and any RDMA code that must match InfiniBand/OPA bitfield layouts exactly.
- Risks: pointer arithmetic on `void *` is a GCC extension; `(1ull << size_bits)` is unsafe when `size_bits == 64`, but the code avoids that in the `<=32` path and uses a different mask expression for `<=64`; descriptor mistakes silently corrupt wire data; non-byte-aligned large fields only warn.
- Study notes: read this together with descriptor tables in `sa_query.c`; the descriptor tables are effectively the protocol schema.
