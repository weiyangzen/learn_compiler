# Research: sources/gcc/gcc/tree-ssa-alias-compare.h

## Purpose
`tree-ssa-alias-compare.h` declares the comparison interface for alias-oriented object references (`ao_ref`) used to reason about semantic equivalence and differences between memory references, including TBAA-sensitive comparisons.

## Important APIs and data structures
- `class ao_compare : public operand_compare`
  - This class aggregates comparison and hashing behavior for alias-object references.
- `enum ao_ref_diff`
  - Bitmask categories describing why two `ao_ref` instances differ:
    - `SEMANTICS`
    - `BASE_ALIAS_SET`
    - `REF_ALIAS_SET`
    - `ACCESS_PATH`
    - `DEPENDENCE_CLIQUE`
- `int compare_ao_refs (ao_ref *ref1, ao_ref *ref2, bool lto_streaming_safe, bool tbaa);`
  - Compares two alias references and reports differences via the bitmask categories above.
- `void hash_ao_ref (ao_ref *ref, bool lto_streaming_safe, bool tbaa, inchash::hash &hstate);`
  - Hashes an alias reference using the same comparison policy dimensions.
- `bool types_equal_for_same_type_for_tbaa_p (tree type1, tree type2);`
  - Exposes a TBAA-oriented type equality predicate.

The file does not define the class methods, only their interface and the difference taxonomy.

## Control flow
- No executable control flow is implemented here.
- The intended usage pattern is:
  - instantiate or use `ao_compare`,
  - compare or hash `ao_ref` objects under optional LTO-streaming-safe and TBAA-sensitive modes,
  - use `types_equal_for_same_type_for_tbaa_p` when a caller needs a lighter type-level compatibility check.
- Within the allowed subset, the visible integration is `tree-sra.cc`, where assignment analysis uses `types_equal_for_same_type_for_tbaa_p` to detect TBAA hazards and disable same-path assumptions.

## Dependencies
- Depends on forward declarations or prior availability of `operand_compare`, `ao_ref`, `inchash::hash`, and `tree`.
- Behavioral implementation is outside this header, so exact compare/hash semantics are not inspectable within the allowed file subset.

## Integration points
- Acts as a boundary between alias analysis semantics and optimizer clients that need stable equality/hashing of memory references.
- The TBAA helper is directly relevant to aggregate scalarization and assignment reasoning, since type-based alias mismatches can make a nominally same-offset copy unsafe to treat as the same access path.

## Risks
- This is a declaration-only view, so consumers must not infer more about the bit meanings than the enum names and brief comment provide.
- The compare/hash interfaces expose policy knobs (`lto_streaming_safe`, `tbaa`) that can materially change results; callers using inconsistent settings could get unstable caching or mismatched equivalence decisions.
- Because `compare_ao_refs` returns a bitmask rather than a boolean, callers can accidentally collapse nuanced differences into a too-simple equal/not-equal interpretation.

## Test/build signals
- Build-time confidence comes from signature compatibility with the out-of-line implementation and with users such as `tree-sra.cc`.
- The enum constants provide a structured signal for tests of alias comparison behavior, but the actual test oracle must live outside this header since no implementation is present here.
- In this subset, the clearest practical signal is whether TBAA-sensitive callers compile and preserve conservative behavior when `types_equal_for_same_type_for_tbaa_p` says types differ.
