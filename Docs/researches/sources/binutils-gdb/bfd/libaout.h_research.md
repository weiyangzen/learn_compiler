# Research: sources/binutils-gdb/bfd/libaout.h

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/libaout.h`
- Purpose: central internal header for BFD’s shared a.out implementation across many variants.
- Important symbols/configuration: architecture-width parameterization (`GET_WORD`, `PUT_WORD`, `NAME`, `JNAME`, `BYTES_IN_WORD`); linker hash types (`aout_link_hash_entry`, `aout_link_hash_table`); `aout_backend_data` callback/config table; `internal_exec` in-memory executable header; machine-type enum; `aoutdata` tdata structure and accessor macros; large prototype surface for generic a.out operations; default `WRITE_HEADERS` macro and `aout_section_merge_with_text_p`.
- Dependencies: `bfdlink.h`, many BFD core types/macros, external a.out format structs declared forward.
- Integration role: this is the shared contract that lets tiny target files such as `i386bsd.c` define formats via macros and callbacks instead of rewriting logic.
- Risks: extremely macro-heavy and configuration-sensitive; compile-time `ARCH_SIZE` changes many type and symbol names. Small macro differences can alter object layout or emitted file semantics.
- Study notes: if studying a.out support, this is the hub; target-specific `.c` files mostly feed knobs into this header’s shared machinery.
