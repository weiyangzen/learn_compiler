# Research: sources/binutils-gdb/ld/emulparams/aarch64gnu.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64gnu.sh`
Purpose: GNU userland AArch64 configuration. Key config: largely matches the FreeBSD/Linux AArch64 userland profile with 64-bit ELF, shared/PIE scripts, `PLT` alignment, and `__data_start` symbol. Dependencies/integration: uses `EXTRA_EM_FILE=aarch64elf`; unlike Linux flavor, no interpreter or libpath suffix logic is added here. Risks/study: this is the generic GNU-side baseline, so OS-specific behaviors must come from wrappers, not this file.
