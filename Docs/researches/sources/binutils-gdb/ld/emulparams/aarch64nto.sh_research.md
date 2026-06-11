# Research: sources/binutils-gdb/ld/emulparams/aarch64nto.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/aarch64nto.sh`
Purpose: QNX Neutrino AArch64 ELF configuration. Key config: `EXTRA_EM_FILE=nto`, QNX interpreter `/usr/lib/ldqnx-64.so.2`, `_btext`/`__data_start`-style symbols, cache-line-aligned PLT, and conditional GOTPLT sizing. Dependencies/integration: OS-specific emulation using AArch64 ELF script template. Risks/study: `SEPARATE_GOTPLT` is expression-based here, unlike fixed numeric settings elsewhere.
