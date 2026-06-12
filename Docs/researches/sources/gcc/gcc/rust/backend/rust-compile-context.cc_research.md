# Research: sources/gcc/gcc/rust/backend/rust-compile-context.cc

## Purpose
This implementation provides singleton construction, builtin-type setup, GCC type hashing/canonicalization support, and closure-binding state management for the shared compile context.

## Important APIs/Data Structures
- `Context::get()` lazily constructs the singleton.
- `Context::Context()` initializes references to the type-check context, frontend mappings, and the mangler, then preloads builtins.
- `setup_builtins()` compiles all builtin Rust types into backend types.
- `type_hasher(tree)` computes a structural hash for GCC type nodes used by `compiled_type_map` and main-variant tracking.
- `push_closure_context`, `pop_closure_context`, `insert_closure_binding`, and `lookup_closure_binding` manage per-closure capture bindings.

## Control Flow
- The first `Context::get()` call constructs the singleton and triggers builtin compilation.
- Type hashing walks GCC type structure recursively, accounting for names, attributes, signatures, array domains, integer ranges, vector sizes, record fields, and pointee types.
- Closure-binding APIs maintain a stack of active closure scopes; inserts and lookups operate on the current top-of-stack closure environment.

## Dependencies
- Includes `rust-compile-type.h` because builtin setup compiles TyTy builtins into GCC trees.
- Uses GCC hashing helpers (`inchash`), tree introspection macros, and `TYPE_HASH`.
- Relies on frontend singleton services `Resolver::TypeCheckContext::get()` and `Analysis::Mappings::get()`.

## Integration Points
- Type canonicalization influences whether equivalent backend types are reused or duplicated.
- Closure lowering in `rust-compile-expr.cc` depends on the closure-binding APIs to map captured variables into generated closure bodies.
- Builtin setup ensures later lowering can resolve core Rust primitive/backend types immediately.

## Risks
- `type_hasher()` is a bespoke structural hash; collisions or omitted structure could cause incorrect type reuse.
- Closure binding management assumes strict stack discipline and asserts when misused.
- Singleton initialization order still matters because builtin compilation can transitively touch other backend services.

## Test/Build Signals
- The code treats malformed closure scope usage as assertion failures.
- Hashing bugs would typically surface as subtle backend miscompilations rather than clean frontend diagnostics.
- Successful lowering of closures and reuse of repeated backend types are the practical integration signals for this file.
