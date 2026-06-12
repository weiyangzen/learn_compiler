# Research: sources/gcc/libcc1/context.hh

## Purpose
This header defines the plugin-side context object that extends `connection` with GCC-specific state. It is the central container for preserved trees, decl-to-address mappings, and interned filenames used during remote front-end operations.

## Important APIs/Data Structures
- Conversion helpers: `convert_out(tree)` and `convert_in(unsigned long long)` cast between GCC `tree` pointers and wire-format integers.
- `decl_addr_value` records a declaration and its concrete address tree.
- `decl_addr_hasher` and `string_hasher` define GCC hash-table policies for declaration and filename caches.
- `plugin_context : connection` owns:
  - `address_map`
  - `preserved`
  - `file_names`
- Public methods: `mark()`, `preserve(tree)`, `get_location_t(...)`.

## Control Flow
1. Plugin entry code creates a `plugin_context` with the RPC file descriptor.
2. Front-end callbacks convert remote handles to `tree` values using `convert_in`.
3. Newly created trees that must survive GCC GC are inserted with `preserve`.
4. Address substitutions are cached in `address_map`, and remote source locations are translated through `get_location_t`.
5. GCC GC later calls `mark` via the registration done in `context.cc`.

## Dependencies
- Depends on GCC core types such as `tree`, `location_t`, and GCC hash-table helpers.
- Inherits transport behavior from `connection.hh`.
- Implementation hooks are in `context.cc`.

## Integration Points
- Used heavily by `libcc1plugin.cc` and `libcp1plugin.cc` when constructing declarations, expressions, and type objects on behalf of GDB.
- `current_context` is the process-global bridge from GCC hooks back into libcc1 state.
- `convert_in`/`convert_out` define the shared object-handle convention across libcc1 marshalling and RPC layers.

## Risks
- The pointer-to-integer cast model assumes both peers agree on pointer width and local process ownership; handles are only meaningful inside the plugin process.
- `preserved` and `address_map` can accumulate state for the lifetime of the compilation.
- Hash-table correctness depends on GCC internal invariants such as stable `DECL_UID` values.

## Test/Build Signals
- Header-level build signal: any mismatch with GCC internal type names or hash-table APIs causes immediate compile failure.
- Runtime signal: incorrect `preserve`/`mark` behavior would show up as use-after-GC crashes in long RPC sessions.
- Address-rewrite functionality in both C and C++ plugins depends on `address_map` semantics declared here.
