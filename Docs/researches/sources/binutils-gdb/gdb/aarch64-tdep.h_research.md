# Research: sources/binutils-gdb/gdb/aarch64-tdep.h

Source group: `group-000274-b2938495464f`
Grouped report: `Docs/researches/groups/group-000274-b2938495464f_research.md`

## `sources/binutils-gdb/gdb/aarch64-tdep.h`
- Purpose: shared declarations for the AArch64 backend, especially the per-architecture state container `aarch64_gdbarch_tdep` and exported entry points used by other AArch64-specific code.
- Important symbols:
  - ABI/register constants: DWARF register numbers, scalar/vector register sizes, `AARCH64_DISPLACED_MODIFIED_INSNS`.
  - `aarch64_gdbarch_tdep`: stores feature-specific register bases, cached pseudo-register types, SME naming/type caches, syscall-record hook, and capability predicates like `has_sve`, `has_pauth`, `has_sme`, `has_gcs`.
  - Exported APIs: `aarch64_read_description`, `aarch64_features_from_target_desc`, `aarch64_process_record`, displaced-step hooks, `aarch64_mte_get_atag`, `aarch64_remove_non_address_bits`.
- Dependencies and integration:
  - Pulls in `arch/aarch64.h`, DWARF frame support, displaced stepping, inferior-run support, and `gdbarch`.
  - Consumers include OS-specific backends and any code needing AArch64 feature layout or helper hooks.
- Risks:
  - Predicate semantics depend on sentinel initialization (`-1` vs `0`); correctness relies on `aarch64_gdbarch_init` setting fields consistently before use.
  - `AARCH64_DISPLACED_MODIFIED_INSNS` is fixed at `1`, so displaced-step relocation logic in the `.c` file assumes at most one emitted instruction buffer slot.
- Study notes:
  - Treat this struct as the contract for all AArch64 feature plumbing; each `*_base`, count, or cached type is populated in `aarch64_gdbarch_init`.
  - The header is small, but it reveals which subsystems are intended to be reused outside the main `.c` file.
