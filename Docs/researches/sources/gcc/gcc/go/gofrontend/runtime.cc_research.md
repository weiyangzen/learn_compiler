# Research: sources/gcc/gcc/go/gofrontend/runtime.cc

## Purpose
`runtime.cc` defines the frontend-side model of runtime and builtin helper functions that generated gccgo code may call. It maps symbolic runtime codes to names and frontend types, builds declarations lazily, converts arguments to the expected ABI-facing shapes, and exposes helpers for emitting call expressions.

## Important APIs/Data Structures
- `enum Runtime_function_type`: compact type code system for runtime parameters/results such as `RFT_INT`, `RFT_STRING`, `RFT_MAP`, `RFT_TYPE`, and several fixed-size string arrays.
- `runtime_function_types[]`: cache of frontend `Type*` objects keyed by `Runtime_function_type`.
- `runtime_function_type(...)`: lazy constructor for the frontend type associated with a runtime type code.
- `convert_to_runtime_function_type(...)`: normalizes an `Expression*` argument by typed cast or unsafe cast to the expected runtime form.
- `Runtime_function`: descriptor struct holding runtime symbol name plus fixed-size parameter/result type arrays.
- `runtime_functions[]`: descriptor table populated from `runtime.def`.
- `runtime_function_declarations[]`: cache of lazily created `Named_object*` declarations indexed by `Runtime::Function`.
- `Runtime::runtime_declaration(...)`: synthesizes a function declaration from one table entry.
- `Runtime::make_call(...)`: variadic helper that produces a `Call_expression*` to a runtime helper.
- `Runtime::convert_types(...)`: forces named runtime-related types through backend conversion.
- `Runtime::name_to_code(...)`: reverse lookup from symbol name to `Runtime::Function`.

## Control Flow
- The file starts by defining the runtime type universe separate from normal Go syntax. `runtime_function_type()` lazily builds each frontend type on demand and caches it in `runtime_function_types[]`.
- Scalar-like types (`bool`, integers, floats, complex, string, pointer) are built or looked up directly; aggregate/runtime-only shapes like slices, maps, channels, interfaces, and fixed-size string arrays are synthesized explicitly.
- `convert_to_runtime_function_type()` is the argument adaptation layer used when emitting calls:
  - simple/scalar categories run through `determine_type` plus `Expression::make_cast` when the actual type differs;
  - slice/map/channel/interface/array categories use `Expression::make_unsafe_cast`;
  - type-descriptor pointers are asserted to already match.
- `runtime_functions[]` is constructed by including `runtime.def`, so the implementation logic is table-driven rather than hardcoded per function.
- `runtime_declaration()` lazily materializes a frontend function declaration from one table row by converting parameter/result codes into anonymous `Typed_identifier_list` entries, constructing a `Function_type`, and marking the declaration with the runtime symbol's asm name.
- `make_call()` validates the requested argument count, obtains the declaration, converts each variadic `Expression*` argument according to the descriptor table, and returns a normal frontend call expression.
- `convert_types()` is a later-phase cleanup pass that verifies and backend-converts any named types that were cached for runtime signatures.
- `name_to_code()` scans the descriptor table to recover a runtime enum code from either a fully qualified runtime symbol or an unprefixed variant.

## Dependencies
- `gogo.h`: required for type determination/verification context during conversions.
- `types.h`: type construction, lookups, interface/array/channel/map synthesis, and backend conversion.
- `expressions.h`: cast construction, unsafe casts, function references, call expressions, integer literals used in array lengths.
- `runtime.h`: public `Runtime` API and `Function` enum.
- `go-system.h`: shared macros/assertions.
- `runtime.def`: authoritative descriptor table included twice with different macro expansions.

## Integration Points
- Code generation and lowering passes can call `Runtime::make_call(...)` instead of manually reconstructing runtime declarations or argument coercions.
- The file depends on `runtime.def` staying in sync with actual libgo/runtime and compiler builtins; every runtime symbol used by frontend-generated code should be represented here.
- `name_to_code()` supports places that create function references first and want to recover the associated runtime enum later.
- `convert_types()` ties this descriptor subsystem into backend type conversion, ensuring synthesized named types used by runtime signatures are finalized before later stages.

## Risks
- The header comment is explicit: nothing in this file guarantees that the compiler's understanding of a runtime function matches the real libgo implementation. Signature drift is the main correctness risk.
- `make_call()` uses a C-style variadic interface, so mismatched `param_count` or argument ordering will fail late or only via assertions.
- Some conversions use unsafe casts by design; if runtime ABI expectations change, these casts may remain type-checkable while becoming semantically wrong.
- `name_to_code()` keeps the last matching code in a linear scan and treats ambiguous names by returning `NUMBER_OF_FUNCTIONS`; changes to symbol naming could introduce subtle collisions.
- Cached global arrays (`runtime_function_types`, `runtime_function_declarations`) assume simple process-wide initialization semantics and are not encapsulated beyond this translation unit.

## Test/Build Signals
- No direct tests are embedded here.
- Build/link signals include successful compilation of runtime-call-using frontend code and compatibility with generated references to libgo runtime helpers and compiler builtins.
- Strong regression coverage would include frontend tests for map/slice/channel lowering, interface conversions, bounds panic paths, print builtins, atomics, and any pass that emits runtime calls through `Runtime::make_call()`.
