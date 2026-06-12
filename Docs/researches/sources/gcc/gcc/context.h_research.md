# Research: sources/gcc/gcc/context.h

## Purpose

`context.h` declares GCC's `gcc::context` abstraction, a holder for one "parallel universe" of compiler-global state. It provides the interface for storing and retrieving key subsystems tied to an active compilation context and declares the global singleton pointer `g` used throughout GCC as shorthand for the current context.

## Important APIs/data structures

- Forward declarations:
  - `class pass_manager;`
  - `class dump_manager;`
  - `struct compiler_channels;`
- `gcc::context` public API:
  - `context ();`
  - `~context ();`
  - `bool have_offload;` indicates whether there are symbols to stream for offloading.
  - `void set_passes (pass_manager *m)` stores the pass manager and asserts it was previously unset.
  - `pass_manager *get_passes ()` returns the pass manager and asserts it exists.
  - `dump_manager *get_dumps ()` returns the dump manager and asserts it exists.
  - `compiler_channels &get_channels () const` returns the compiler event channels by reference and asserts they exist.
- Private owned state:
  - `pass_manager *m_passes;`
  - `dump_manager *m_dumps;`
  - `compiler_channels *m_channels;`
- Global integration surface:
  - `extern gcc::context *g;`

## Control flow

1. Client code includes this header to access the context interface without requiring full definitions of the managed subsystem types.
2. A `gcc::context` instance is constructed elsewhere, after which `m_dumps` and `m_channels` are expected to be available and `m_passes` remains unset until explicit installation.
3. `set_passes` is a one-time publication method. It asserts `!m_passes` before assignment, establishing an invariant that the pass manager is installed only once per context.
4. Accessors `get_passes`, `get_dumps`, and `get_channels` all assert non-null backing state before returning it, making misuse fail fast in checking builds.
5. External code can reference the active context through the global pointer `g`, which acts as the current singleton context rather than passing a context parameter through every call.

## Dependencies

- The header itself depends only on previously visible GCC assertion support for inline `gcc_assert` calls; it avoids including the full subsystem headers by using forward declarations.
- Concrete implementations of the managed types live in other GCC headers and source files, notably pass management, dump handling, and compiler event channel infrastructure.
- Destruction and allocation semantics are not visible here and are supplied by `context.cc`.

## Integration points

- Serves as a narrow interface boundary between generic GCC code and the concrete subsystems that make up global compiler state.
- Enables other modules to interact with pass scheduling, dump-file production, and compiler event broadcasting through a shared context object.
- The global `g` declaration is the primary integration point for legacy or broadly shared code paths that need ambient compiler context.
- The use of forward declarations reduces compile-time coupling for includers, while still exposing enough of the API for common context access patterns.

## Risks

- `have_offload` is public mutable state, so any code with a context pointer can toggle it without encapsulation.
- Raw pointers and manual ownership semantics are exposed indirectly by the API contract, which increases the risk of lifetime mistakes compared with stricter ownership wrappers.
- The interface relies on `gcc_assert`; misuse may be caught only in assertion-enabled builds and degrade into undefined behavior if invariants are violated in production-style builds.
- The global singleton pattern around `g` encourages ambient state coupling and can complicate reentrancy, testing isolation, and concurrency.

## Test/build signals

- Build signals:
  - The header should compile cleanly with only forward declarations, confirming that includers do not need the full subsystem definitions for basic context access.
  - Inline accessor bodies require `gcc_assert` to be visible through prior includes in translation units that include this header.
- Runtime signals:
  - Assertion failures from `set_passes`, `get_passes`, `get_dumps`, or `get_channels` indicate context lifecycle or initialization-order bugs.
  - Correct integration is evidenced by a single active `g` whose subsystems remain valid for the duration of compilation work.
