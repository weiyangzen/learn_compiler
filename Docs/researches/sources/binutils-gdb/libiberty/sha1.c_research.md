# Research: sources/binutils-gdb/libiberty/sha1.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/sha1.c`
- Purpose: SHA-1 implementation for streaming, buffer hashing, and optional x86 SHA-extension acceleration.
- Important symbols/config: public API includes `sha1_init_ctx`, `sha1_read_ctx`, `sha1_finish_ctx`, `sha1_stream`, `sha1_buffer`, `sha1_process_bytes`, `sha1_choose_process_bytes`; core compression is `sha1_process_block`; hardware path is `sha1_hw_process_bytes`/`sha1_hw_process_block` under `HAVE_X86_SHA1_HW_SUPPORT`.
- Dependencies/integration: uses `sha1.h`, `config.h`, optional `x86intrin.h`/`cpuid.h`, and `unlocked-io.h`; consumers can select a processing function at runtime based on CPU features.
- Risks/study notes: SHA-1 is cryptographically obsolete for collision resistance; code is careful about endian conversion and some unaligned inputs, but relies on alignment guarantees in result buffers; software and hardware byte-processing paths are duplicated, so maintenance drift is a concern.
