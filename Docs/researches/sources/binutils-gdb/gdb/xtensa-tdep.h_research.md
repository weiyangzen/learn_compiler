# Research: sources/binutils-gdb/gdb/xtensa-tdep.h

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/xtensa-tdep.h`
- Purpose: Xtensa tdep data model. It defines register kinds/groups/flags, register descriptors, call ABI enums, and the `xtensa_gdbarch_tdep` structure carried by `gdbarch`.
- Important symbols: `xtensa_register_type_t`, `xtensa_register_group_t`, `xtensa_target_flags_t`, `xtensa_mask_t`, `xtensa_register_t`, `XTREG`/`XTREG_END` macros, `call_abi_t`, `ctype_cache`, and `xtensa_gdbarch_tdep`.
- Dependencies: `arch/xtensa.h`, `gdbarch.h`, and many `xtensa-config.h` macros (`XCHAL_*`, `XSHAL_*`) that seed defaults.
- Integration role: shared contract between generated Xtensa register/config data and runtime code in `xtensa-tdep.c`/`xtensa-linux-*`.
- Risks: field defaults are tightly coupled to generated config headers and register numbering conventions; `XTENSA_TDEP_VERSION` must track incompatible struct/config changes; group-bit construction in `XTREG` is macro-heavy and non-obvious.
