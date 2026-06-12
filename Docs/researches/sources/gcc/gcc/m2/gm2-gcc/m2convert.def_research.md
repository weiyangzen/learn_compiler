# Research: sources/gcc/gcc/m2/gm2-gcc/m2convert.def

## Purpose
`m2convert.def` is the Modula-2 definition-module view of the conversion layer implemented in `m2convert.cc`. It exposes C-backed conversion procedures to other gm2 modules while documenting intended semantics in Modula-2 terms.

## Important APIs/data structures
- Public procedures mirror the conversion surface:
  - `ToWord`, `ToCardinal`, `ToInteger`, `ToBitset`, `ToLoc`, `ToPIMByte`
  - `BuildConvert`
  - `ConvertConstantAndCheck`
  - `ConvertString`
  - `GenericToType`
- Imported types are only `location_t` and `tree`, keeping the module as a thin ABI declaration rather than a semantic container.

## Control flow
- There is no executable logic in the `.def` file. Control flow is externalized to `m2convert.cc`.
- The comments define the expected semantic contract: ordinary `VAL` conversions, constant-only checked conversion, string conversion, and generic system-type coercion.

## Dependencies
- Imports `location_t` and `tree` from `gcctypes`.
- Uses `DEFINITION MODULE FOR "C"` to bind Modula-2 declarations to C/C++ symbols emitted by the front end.

## Integration points
- Consumed by Modula-2 parts of the compiler that need to call into the GCC-tree conversion layer.
- Acts as the contract bridge between Modula-2 modules and the C++ implementation in `m2convert.cc` and `m2convert.h`.

## Risks
- The declaration for `ConvertToPtr` does not match the C header exactly. The `.def` declares `PROCEDURE ConvertToPtr (p: tree) : tree`, while the C header exposes `m2convert_ConvertToPtr(location_t, tree)` and `m2convert_convertToPtr(location_t, tree)`. That interface drift is a maintenance hazard.
- Comments describe `BuildConvert` overflow behavior in terms that are easy to misread: the C implementation uses `checkOverflow` to decide whether to invoke checked conversion warnings, not to “suppress overflow checking” in a broader semantic sense.

## Test/build signals
- No tests or executable code live here.
- Build signal is interface binding correctness: if this module drifts from the C header or symbol naming convention, Modula-2 code generation or module binding will fail.
