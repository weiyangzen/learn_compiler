# Research: sources/binutils-gdb/ld/emulparams/aarch64linux32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64linux32.sh`
Purpose: Linux ILP32 AArch64 emulation. Key config: 32-bit ELF on AArch64, `LIBPATH_SUFFIX=ilp32`, interpreter `/lib/ld-linux-aarch64_ilp32.so.1`. Dependencies/integration: userland ILP32 Linux variant with shared/PIE generation. Risks/study: ILP32 on AArch64 is niche; path suffix and interpreter naming are the ABI-defining details.
