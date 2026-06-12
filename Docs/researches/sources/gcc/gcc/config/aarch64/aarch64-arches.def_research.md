# Research: sources/gcc/gcc/config/aarch64/aarch64-arches.def

**Purpose**  
Defines the catalog of named AArch64 architecture levels and the feature implications associated with each level.

**Important APIs/Data Structures**  
This is an X-macro file of `AARCH64_ARCH(NAME, CORE, ARCH_IDENT, ARCH_REV, FLAGS)` records. Entries cover Armv8.x, Armv8-R, and Armv9.x families, with each record naming a representative core, a unique enum-friendly identifier, a major revision, and a feature implication set.

**Control Flow**  
No standalone runtime flow exists. Behavior comes from whichever includer defines `AARCH64_ARCH` and consumes the list to generate enums, tables, or parser metadata.

**Dependencies**  
Depends on includers defining `AARCH64_ARCH` consistently and on feature names like `SIMD`, `LSE`, `SVE2p1`, and `CMPBR` being meaningful in the includer's context.

**Integration Points**  
Used by AArch64 target code and build logic that need a single source of truth for named architecture levels and implied feature sets.

**Risks**  
The list is authoritative metadata. Any omission or wrong implication set can distort user-visible `-march` behavior, feature gating, or generated architecture tables throughout the backend.

**Test/Build Signals**  
Signals are parser/help tests for supported architecture names and feature implication tests that validate the generated tables against expected `-march` semantics.
