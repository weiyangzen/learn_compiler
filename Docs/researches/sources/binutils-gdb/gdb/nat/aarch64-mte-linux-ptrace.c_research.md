# Research: sources/binutils-gdb/gdb/nat/aarch64-mte-linux-ptrace.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-mte-linux-ptrace.c`
- Purpose: ptrace-based read/write support for AArch64 Memory Tagging Extension allocation tags.
- Important symbols/config: `aarch64_mte_fetch_memtags`, `aarch64_mte_store_memtags`, `prepare_tag_vector`, and the error helpers for `PTRACE_PEEKMTETAGS`/`PTRACE_POKEMTETAGS`.
- Dependencies/integration: depends on MTE granule helpers from `arch/aarch64-mte.h`, Linux ptrace constants, and `gdb::byte_vector`.
- Risks/study notes: kernel operations may return partial tag counts, so both fetch and store loop until completion. `prepare_tag_vector` takes `max_size` but ignores it in favor of `AARCH64_MTE_TAGS_MAX_SIZE`, which suggests API drift or a latent bug.
- Study notes: repeated tag patterns are supported by modulo-indexing `tags[(pos + i) % tag_count]`, which is useful for fill-style writes.
