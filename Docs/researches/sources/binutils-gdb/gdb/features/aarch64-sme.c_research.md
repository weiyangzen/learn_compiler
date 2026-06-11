# Research: sources/binutils-gdb/gdb/features/aarch64-sme.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-sme.c`
Purpose: hand-written dynamic builder for AArch64 SME state whose sizes depend on runtime streaming vector length `svl`. Important symbols/config: `create_feature_aarch64_sme`, registers `svg`, `svcr`, `za`, types `svcr_flags`, `sme_bv`, `sme_bvv`, and `za` bit size `pow(svl, 2) * 8`. Dependencies/integration: unlike XML-generated features, this is programmatic because `ZA` is matrix-sized and depends on discovered hardware state. Risks/study: runtime sizing and `std::pow` use are the key complexity; study how `svl` maps to bytes, vectors, and matrix dimensions.
