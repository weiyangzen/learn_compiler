# Research: sources/binutils-gdb/ld/emulparams/aarch64linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64linux.sh`
Purpose: Linux AArch64 ELF emulation. Key config: base AArch64 ELF plus Linux `LIBPATH_SUFFIX=64` for matching emulations and `ELF_INTERPRETER_NAME="/lib/ld-linux-aarch64.so.1"`. Dependencies/integration: sources `dt-relr.sh`; used for Linux shared/PIE binaries and library search path generation. Risks/study: library search policy depends on both `$target` and `$EMULATION_NAME`, so multilib behavior is configured here, not in generic code.
