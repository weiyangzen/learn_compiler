# Research: sources/binutils-gdb/include/sha1.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sha1.h`
- Purpose: public SHA-1 API and portable 32-bit type selection.
- Important symbols: `sha1_uint32`, `sha1_uintptr`, `struct sha1_ctx`, init/process/final/read/stream/buffer APIs, and `sha1_choose_process_bytes` for CPU-specific dispatch.
- Portability model: chooses a 32-bit unsigned type via libc typedefs, stdint/sys types, or limits-based fallback without requiring executable test probes.
- Integration role: shared hashing utility for tools needing incremental or one-shot SHA-1.
- Risks/study notes: comments say digest output is little-endian byte order, which is an API contract callers must respect; `sha1_process_block` requires `len` multiple of 64; fallback type deduction intentionally causes compilation failure if no 32-bit unsigned type can be inferred.
