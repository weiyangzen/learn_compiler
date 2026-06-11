# Research: sources/binutils-gdb/ld/ld.h

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/ld.h`
Purpose: Main public/internal ld header defining common macros, i18n wrappers, CLI/config structures, wildcard/sorting types, linker-phase accounting APIs, and global config declarations. Important symbols: `args_type command_line`, `ld_config_type config`, wildcard structures, `EMULATION_ENVIRON`, `TARGET_ENVIRON`, orphan-handling enum, phase enum/APIs, and `abort()` remapped to `ld_abort`. Dependencies/integration: included widely across ld; depends on libc locale/i18n, BFD scalar types, and backend code that fills/reads `command_line` and `config`. Risks/study: this file is the control-plane schema for linker behavior; many booleans correspond directly to CLI options or script directives, and `abort` macro replacement affects diagnostics.
