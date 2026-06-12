# Research: sources/gcc/gcc/d/intrinsics.def

## Purpose
`intrinsics.def` is the declarative source of truth for D frontend intrinsics known to GDC. It enumerates each intrinsic's internal enum code, optional GCC builtin mapping, D-visible name and module, mangled signature decoration, CTFE-only status, and whether a runtime fallback implementation exists.

## Important APIs/data structures
- `DEF_D_INTRINSIC(CODE, BUILTIN, NAME, MODULE, DECO, CTFE, FALLBACK)`: master macro contract consumed by `intrinsics.cc`.
- Helper macros:
  - `DEF_D_BUILTIN`: compiler intrinsic with no runtime implementation.
  - `DEF_D_LIB_BUILTIN`: compiler intrinsic that also has a D library fallback.
  - `DEF_CTFE_BUILTIN`: intrinsic treated specially only during CTFE while still backed by runtime/library code.
- The entries themselves define families for `core.bitop`, `core.volatile`, `core.checkedint`, `core.math`, `std.math.*`, and vector helpers such as `shuffle`, `convertvector`, and unaligned load/store.

## Control flow
This file has no runtime control flow; its control flow is preprocessor-driven. The including translation unit defines `DEF_D_INTRINSIC` differently depending on what it needs:
- in `intrinsics.cc`, it materializes `intrinsic_decls[]` rows;
- elsewhere it can be used to derive enum mappings or dispatch tables.

The important semantic flow is encoded in the fields. Recognition in `maybe_set_intrinsic` uses `NAME`, `MODULE`, and `DECO`; lowering in `maybe_expand_intrinsic` uses `CODE` and `BUILTIN`; indirect-call legality in `maybe_reject_intrinsic` uses `FALLBACK`; and CTFE behavior uses `CTFE`.

## Dependencies
- Consumed by `sources/gcc/gcc/d/intrinsics.cc` through macro redefinition.
- Depends on enum names such as `INTRINSIC_BSF` and builtin constants such as `BUILT_IN_COSF` already existing in included GCC/D headers.
- Encodes mangled D signature strings, so it depends indirectly on the D ABI's mangling stability.

## Integration points
- Tightly coupled to D runtime/standard-library declarations in modules like `core.bitop`, `core.math`, `std.math.traits`, and `std.math.exponential`.
- Tightly coupled to GCC builtin availability. Entries that name a `BUILT_IN_*` require that the target/backend exposes a compatible builtin declaration.
- The `DECO` field is the bridge between user-visible D declarations and compiler-side intrinsic recognition.

## Risks
- Signature decorations are brittle. Any ABI or declaration drift requires synchronized updates here.
- Incorrect `FALLBACK` metadata changes language behavior for taking addresses of intrinsic functions or calling through aliases.
- Incorrect `CTFE` flags can make compile-time evaluation diverge from runtime lowering.
- The file mixes several semantic categories (pure builtin mapping, CTFE special casing, runtime fallback), so editing one entry without understanding all three can cause subtle regressions.

## Test/build signals
- Breakage tends to appear as intrinsic recognition failure rather than compile failure: direct calls stop lowering, CTFE support disappears, or address-taking starts erroring.
- Useful coverage includes direct-import tests for each listed module/function pair and negative tests that verify bad declarations are rejected.
- Since this file is data-only, build issues usually surface in generated behavior from `intrinsics.cc` rather than parser/compiler diagnostics in this file itself.
