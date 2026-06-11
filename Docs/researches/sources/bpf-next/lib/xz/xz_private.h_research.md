# Research: sources/bpf-next/lib/xz/xz_private.h

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_private.h`
- Purpose: internal portability/configuration header for the XZ subtree.
- Important symbols/configuration: kernel vs userspace include split, `DEC_IS_SINGLE/PREALLOC/DYNALLOC/MULTI` macros, BCJ feature synthesis into `XZ_DEC_BCJ`, convenience macros `memeq`, `memzero`, `get_le32`, and internal prototypes for `xz_dec_lzma2_*` and BCJ APIs.
- Dependencies/config: maps Kconfig symbols such as `CONFIG_XZ_DEC_X86`, `CONFIG_XZ_DEC_MICROLZMA` into local compile-time feature macros. Special-cases `XZ_PREBOOT`.
- Integration role: central compile-time contract binding the implementation files together and adapting them to kernel or non-kernel environments.
- Risks: this header controls large dead-code regions and memory/allocation behavior; mismatched macro assumptions can radically change semantics.
- Study notes: read this before the decoder sources if you need to know which code is even active in a given build.
