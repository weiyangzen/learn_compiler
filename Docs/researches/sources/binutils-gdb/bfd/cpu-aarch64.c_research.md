# Research: sources/binutils-gdb/bfd/cpu-aarch64.c

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/cpu-aarch64.c`
Purpose: defines the AArch64 `bfd_arch_info_type` chain plus custom compatibility, scanning, and special-symbol recognition. Important symbols: `compatible`, `scan`, `processors[]`, `bfd_aarch64_arch`, `bfd_aarch64_arch_llp64`, `bfd_aarch64_arch_ilp32`, `bfd_is_aarch64_special_symbol_name`, and the `LLP64_DEFAULT`/`AARCH64_DEFAULT` selection keyed off `DEFAULT_VECTOR`. Dependencies/integration: uses `libiberty` case-insensitive string helpers and `cpu-aarch64.h` symbol-type masks; this arch family is selected when AArch64 backends are compiled. Risks/study notes: compatibility explicitly forbids mixing ILP32 and LLP64 data models, and the default-arch choice depends on build-time vector macros rather than runtime policy.
