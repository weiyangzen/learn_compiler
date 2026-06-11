# Research: sources/binutils-gdb/gdb/arch/aarch64-mte-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-mte-linux.h`
- Purpose: Linux-specific MTE constants plus pack/unpack declarations.
- Important symbols: `AARCH64_HWCAP2_MTE`, `AARCH64_LINUX_SIZEOF_MTE_REGSET`, `AARCH64_SEGV_MTEAERR`, `AARCH64_SEGV_MTESERR`.
- Dependencies/integration: connects auxv/signal/regset ABI to the tag-packing helpers.
- Risks: constant correctness is ABI-sensitive.
- Study notes: this header separates Linux transport/fault details from generic MTE logic in `aarch64-mte.h`.
