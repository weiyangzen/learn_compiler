# Research: sources/binutils-gdb/gdb/arch/aarch64-mte-linux.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-mte-linux.c`
- Purpose: pack/unpack AArch64 MTE allocation tags between one-tag-per-byte and packed two-tags-per-byte Linux formats.
- Important symbols: `aarch64_mte_pack_tags`, `aarch64_mte_unpack_tags`.
- Dependencies/integration: operates on `gdb::byte_vector`; likely used around Linux ptrace/regset/memory-tag transport.
- Risks: `skip_first` in unpacking deliberately discards the first unpacked nibble position; consumers must match kernel layout exactly or tag alignment will shift.
- Study notes: purely data-layout conversion, no address/tag semantics here.
