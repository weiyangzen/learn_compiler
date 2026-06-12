# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/stdlib.mli

## Purpose
Captures the modern OCaml standard library surface, combining primitive operators, exceptions, conversions, modules, and channel operations. This `stdlib` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `fpclass`, `in_channel`, `out_channel`, `open_flag`, `ref`, `result`, `format6`, `format4`, `format`.
- Module and functor surface: `LargeFile`, `Arg`, `Array`, `ArrayLabels`, `Atomic`, `Bigarray`, `Bool`, `Buffer`, `Bytes`, `BytesLabels`.
- Representative values/functions: `invalid_arg`, `failwith`, `min`, `max`, `abs`, `max_int`, `min_int`, `lnot`, `infinity`, `neg_infinity`, `nan`, `max_float`.
- Low-level externals: `raise`, `raise_notrace`, `(=)`, `(<>)`, `(<)`, `(>)`, `(<=)`, `(>=)`.
- Exceptions and error signals: `Exit`, `Match_failure`, `Assert_failure`, `Invalid_argument`, `Failure`, `Not_found`, `Out_of_memory`, `Stack_overflow`.

## Control Flow
The file exposes the top-level execution vocabulary rather than one algorithm; control flow emerges from whichever subset of operators, exceptions, channels, and modules downstream code chooses to use.

## Dependencies
- Explicit module references in the signature: `CamlinternalFormatBasics`.
- Runtime/compiler primitive bindings: `%raise`, `%raise_notrace`, `%equal`, `%notequal`, `%lessthan`, `%greaterthan`, `%lessequal`, `%greaterequal`, `%compare`, `%eq`, `%noteq`, `%boolnot`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It is the compatibility anchor for downstream code that expects the full standard-library surface to be available through one module path. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- This umbrella signature is large and version-sensitive, so small upstream changes can ripple widely through compatibility wrappers.
- Several operations can signal failure through declared exceptions, so callers need explicit error-path coverage in addition to nominal behavior tests.

## Test/Build Signals
- Signature inventory from this file: `9` type declarations, `0` module types, `58` modules/functors, `89` `val` items, `94` `external` bindings, `13` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
