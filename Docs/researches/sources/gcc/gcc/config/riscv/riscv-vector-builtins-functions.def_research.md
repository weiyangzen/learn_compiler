# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-functions.def

## Purpose
This file is the declarative inventory of RVV intrinsic families. Each `DEF_RVV_FUNCTION(...)` entry names a builtin base, a naming/build shape, a supported predication set, and an operand/type schema. The file is designed for repeated inclusion under different macro definitions so other generator code can derive builtin tables, declarations, and related metadata from a single source of truth.

## Important APIs and Data Structures
- `DEF_RVV_FUNCTION(NAME, SHAPE, PREDS, OPS_INFO)` is the central macro contract.
  - `NAME` maps to a `bases::NAME` singleton in the base registry.
  - `SHAPE` maps to a `shapes::SHAPE` object in the shape registry.
  - `PREDS` names a predication set such as `full_preds`, `none_preds`, `none_m_preds`, or `none_tu_preds`.
  - `OPS_INFO` names an operand/return type descriptor bundle such as `iu_vvv_ops`, `all_v_scalar_const_ptr_ops`, or tuple/crypto-specific schemas.
- `REQUIRED_EXTENSIONS` is redefined across sections to associate entries with target feature gates such as `VECTOR_EXT`, `VECTOR_EXT_NO_XTHEAD`, `ZVBB_EXT`, `ZVKNED_EXT`, and BF16-related extensions.
- The file is organized by ISA/manual sections: configuration, loads/stores, integer ALU, floating-point ALU, mask operations, permutation, tuple helpers, crypto vector extensions, and BF16 extensions.

## Control Flow
- There is no runtime control flow; the file is a preprocessor-driven data source.
- The effective generation flow is:
  1. a consumer defines `DEF_RVV_FUNCTION`,
  2. this file is included,
  3. each macro invocation emits consumer-specific code or table entries,
  4. the consumer may include it again with a different macro body for another pass.
- Extension-gating flow is encoded through blocks that `#define REQUIRED_EXTENSIONS`, emit a sequence of entries, then `#undef` or redefine it for the next family.
- The order matters semantically only to the consumers that preserve inclusion order; the file itself is intentionally declarative.

## Dependencies
- Depends on consumers to define `DEF_RVV_FUNCTION`; otherwise the local fallback macro expands to nothing.
- Depends on the existence of matching base symbols, shape symbols, predication tables, and operand-info descriptors supplied by adjacent RVV builtin infrastructure.
- Uses extension macros such as `VECTOR_EXT`, `VECTOR_EXT_NO_XTHEAD`, and various crypto/BF16 feature combinations that must be defined by surrounding headers.
- Indirectly depends on `riscv-vector-builtins-bases.*` and `riscv-vector-builtins-shapes.*` because the identifiers named here are expected to resolve into those registries.

## Integration Points
- This file is the bridge between declarative intrinsic coverage and generated compiler-facing builtin registrations.
- `riscv-vector-builtins-shapes.cc` provides the shape objects that interpret the `SHAPE` field here.
- `riscv-vector-builtins-bases.cc` provides the semantic lowering objects keyed by `NAME`.
- The operand/type descriptors referenced here determine which vector types, scalar types, tuple forms, index EEWs, and predication variants become visible to users of GCC RVV intrinsics.
- The later crypto and BF16 sections show that the file is also the expansion point for non-core RVV extensions, not just baseline vector ISA coverage.

## Risks
- Synchronization is the main risk: each line assumes corresponding base names, shape names, predication tables, and operand descriptor bundles all exist and agree.
- Macro-driven inventories are easy to extend but hard to statically validate; a typo can silently drop or miswire a family depending on how the file is consumed.
- Extension block boundaries are significant. A misplaced `REQUIRED_EXTENSIONS` define or undef can expose builtins under the wrong target features.
- Because some families appear in many operand variants, missing one form can create user-visible API gaps that are tedious to detect manually.
- Repeated inclusion is powerful but brittle; consumers rely on strict macro hygiene, especially the final `#undef DEF_RVV_FUNCTION`.

## Test/Build Signals
- Build success depends on all referenced identifiers resolving during the consuming generation passes.
- Coverage quality is reflected by whether GCC exposes the expected intrinsic overloads for enabled extensions and rejects unavailable ones when feature macros are absent.
- The section structure mirrors ISA chapters, which is a useful review signal but not a correctness guarantee.
- No tests or builds were run during this research task.
