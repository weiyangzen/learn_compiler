# Research: sources/gcc/gcc/go/gofrontend/runtime.h

## Purpose
`runtime.h` declares the public frontend API for runtime helper calls used by generated gccgo code. It exposes a stable enum of runtime helper identifiers and the small set of static operations needed by the rest of the frontend to emit and normalize runtime calls.

## Important APIs/Data Structures
- `class Runtime`: namespace-like holder for runtime helper facilities.
- `enum Function`: generated from `runtime.def`, providing one enum constant per known runtime/builtin helper plus `NUMBER_OF_FUNCTIONS`.
- `static Call_expression* make_call(Gogo*, Function, Location, int, ...)`: creates a frontend call expression targeting one runtime helper.
- `static void convert_types(Gogo*)`: converts runtime-related types to backend form.
- `static Function name_to_code(const std::string&)`: reverse maps a runtime/builtin name to its enum code.
- `static Named_object* runtime_declaration(Function)`: private lazy declaration builder used internally by `make_call`.

## Control Flow
- The header indicates a table-driven design: `Function` values are not handwritten but preprocessor-generated from `runtime.def`.
- Users of this API are expected to identify the desired helper by enum, then call `make_call(...)` with a `Gogo` context, source location, and runtime arguments.
- Type conversion is a separate phase through `convert_types(...)`, which suggests runtime signatures may cache type objects that need later backend normalization.
- `name_to_code(...)` provides a lookup path in the opposite direction for code that starts from a textual builtin/runtime name.

## Dependencies
- Forward declarations show direct ties to `Gogo`, `Type`, `Named_object`, and `Call_expression`.
- The enum depends on inclusion of `runtime.def`, making that file part of this header's effective interface.
- Consumers also need `Location` and `std::string` support from surrounding headers/includes in the frontend build.

## Integration Points
- Frontend lowering code can include this header to avoid hardcoding runtime symbol names or signatures.
- The enum generated here must stay aligned with the descriptor table generated in `runtime.cc`; both derive from `runtime.def`.
- Any code that constructs builtin/runtime call expressions, or needs to classify a function reference as a runtime helper, will route through this interface.

## Risks
- `make_call(...)` is variadic, so misuse is easy if callers pass the wrong count or argument types.
- Because the enum is generated from `runtime.def`, reorderings or insertions change numeric values; code should treat the enum symbolically, not persist or assume fixed ordinals.
- The header presents a compact API but hides substantial runtime-signature logic in the implementation; callers must trust that `runtime.def` and `runtime.cc` remain synchronized.

## Test/Build Signals
- This header is validated by successful compilation of frontend code that includes it.
- The strongest build signal is consistent enum generation from `runtime.def` and successful linkage with `runtime.cc`.
- Runtime-helper-heavy frontend tests provide indirect coverage by exercising `make_call`, `name_to_code`, and type conversion paths.
