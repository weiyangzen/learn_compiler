# Research: sources/gcc/gcc/analyzer/known-function-manager.h

## Purpose
Declares the manager responsible for storing analyzer `known_function` models and selecting the correct model for a call site by builtin id, internal function id, or identifier spelling.

## Important APIs/Data Structures
- Public API: constructor/destructor, four `add` overloads, `add_std_ns`, `get_match`, `get_internal_fn`.
- Private helpers: builtin lookup, identifier lookup, and `std::` namespace lookup.
- Internal storage: two hash maps keyed by interned `tree` identifiers and one `CFN_LAST`-sized combined-function array.
- Declares factory `make_kf_strlen()`.

## Control Flow
- Registration happens at analyzer startup.
- Later call-site dispatch asks `get_match`, which combines name/id lookup with `known_function::matches_call_types_p` precondition enforcement.

## Dependencies
- Includes `analyzer/analyzer-logging.h`.
- Uses `known_function`, `call_details`, GCC builtin/internal-fn enums, and `tree` identifiers through transitive includes.

## Integration Points
- Sits between registration code in `kf*.cc` and transfer-function execution at call handling sites.
- Designed to support both core analyzer registrations and plugin-supplied known-function models.

## Risks
- Raw-pointer ownership model requires careful consistency with registration and destruction.
- Combined storage of builtin and internal-fn handlers in one array relies on stable enum layout assumptions.

## Test/Build Signals
- Primarily an API declaration; behavior is validated by the `.cc` implementation and by analyzer call-model regression tests.
