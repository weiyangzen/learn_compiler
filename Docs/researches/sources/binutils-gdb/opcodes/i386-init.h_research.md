# Research: sources/binutils-gdb/opcodes/i386-init.h

Source group: `group-000548-bf40d527202e`
Grouped report: `Docs/researches/groups/group-000548-bf40d527202e_research.md`

## `sources/binutils-gdb/opcodes/i386-init.h`
Auto-generated initializer header produced by `i386-gen.c`. It materializes x86 feature masks as preprocessor macros, encoding both direct feature/profile membership and reverse-dependency closure used by opcode CPU matching.

Important symbols/configuration:
- `CPU_<NAME>_FLAGS`: direct masks for single features (`CPU_SSE2_FLAGS`, `CPU_VAES_FLAGS`) and synthetic CPU profiles (`CPU_GENERIC64_FLAGS`, `CPU_ZNVER6_FLAGS`, `CPU_AVX10_2_FLAGS`).
- `CPU_ANY_<NAME>_FLAGS`: reverse-dependency masks identifying features/extensions that should also be considered when `<NAME>` is disabled or queried transitively (`CPU_ANY_AVX_FLAGS`, `CPU_ANY_XSAVE_FLAGS`, `CPU_ANY_64_FLAGS`).
- Macro payload shape is uniform: `{ { bit, bit, ... } }`, matching the underlying `i386_cpu_flags` storage layout expected by consumers.
- Visible content shows both old baseline CPUs (`186`..`686`, `8087`, `387`) and newer ISA/features (`APX_*`, `AMX_*`, `AVX10_*`, `SEV_ES`, `SNP`, `RMP*`), confirming this file is the central generated capability catalog.

Dependencies and integration role:
- The file is tightly coupled to enum ordering in `i386-opc.h` and generator sorting/validation in `i386-gen.c`.
- Consumed as compile-time data by opcode/assembler matching logic; it avoids recomputing dependency closures at runtime.
- Composite profiles encode generator-resolved prerequisites, e.g. `CPU_GENERIC64_FLAGS`/`CPU_ZNVER*` already include lower-level prerequisite bits.

Risks:
- Manual edits are invalid by design; regeneration is the only safe update path.
- Because the representation is positional and dense, any consumer compiled against mismatched enum definitions will misinterpret every mask.
- `CPU_ANY_*` semantics are non-obvious unless you know the generator’s reverse-dependency rules and special cases (`64`, x87, POPCNT, APX/AMX interactions).
- The file is large and mechanically repetitive, so review should focus on whether the generator’s dependency rules changed, not on hand-inspecting bit rows.

Study notes:
- Compare paired macros to understand closure rules: direct `CPU_AVX_FLAGS` vs reverse `CPU_ANY_AVX_FLAGS`, direct `CPU_AMX_TILE_FLAGS` vs `CPU_ANY_AMX_TILE_FLAGS`.
- Profile macros are useful sanity checks for dependency propagation; `CPU_UNKNOWN_FLAGS` is especially informative because it starts from “almost everything enabled” minus explicit exclusions.
- When tracing a feature bug, inspect the generator’s `isa_dependencies[]` and then verify the resulting `CPU_*` and `CPU_ANY_*` macro rows here.
