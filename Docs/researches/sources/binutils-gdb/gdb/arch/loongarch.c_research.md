# Research: sources/binutils-gdb/gdb/arch/loongarch.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/loongarch.c`
- Purpose: constructs LoongArch target descriptions and, in non-gdbserver builds, caches them by architectural feature set.
- Important symbols: `loongarch_create_target_description`, `loongarch_lookup_target_description`, `loongarch_gdbarch_features_hasher`, and the `loongarch_tdesc_cache` `std::unordered_map`.
- Dependencies/integration: depends on `loongarch.h`, `gdbsupport/tdesc.h`, and generated feature sources `base32.c`, `base64.c`, `fpu.c`, `lsx.c`, `lasx.c`, `lbt.c`. The returned `target_desc` is used to select/create matching `gdbarch` instances.
- Risks/study notes: creation is only partially feature-gated. `xlen` affects base register set and architecture string, but FPU/LSX/LASX/LBT features are always created, and cache correctness depends on `loongarch_gdbarch_features` equality/hash in `loongarch.h`.
