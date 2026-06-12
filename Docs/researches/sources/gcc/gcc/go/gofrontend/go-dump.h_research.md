# Research: sources/gcc/gcc/go/gofrontend/go-dump.h

## Purpose
- `go-dump.h` declares the lightweight frontend registry type used to manage `-fgo-dump-XXX` debug flags. It lets any subsystem advertise a named dump switch without central coordination.

## Important APIs/Data Structures
- `class Go_dump` stores three pieces of state: a linked-list pointer `next_`, the dump name `name_`, and the enabled flag `is_enabled_`.
- The constructor `Go_dump(const char* name)` is the registration mechanism.
- `is_enabled() const` is the primary query used by dump-producing code.
- `static bool enable_by_name(const char*)` is the lookup and activation API.

## Control Flow
- A dump site declares a `Go_dump` object, typically with static storage duration.
- Construction links the object into the global registry implemented in `go-dump.cc`.
- Later, option-handling code calls `enable_by_name`, and dump-producing code checks `is_enabled()` before emitting output.

## Dependencies
- The header is intentionally self-contained and depends only on basic C++ class support; it does not include backend, AST, or driver headers.
- Its implementation companion `go-dump.cc` provides the actual registry storage and C bridge.

## Integration Points
- AST dumping and other debug output features in the Go frontend use this type to connect local dump logic to global option handling.
- Option parsing code can remain outside the AST layer by talking only to the C wrapper in the implementation file.

## Risks
- The API assumes registration by object construction, so creating a `Go_dump` on the stack or with unexpected lifetime would produce confusing transient registry entries.
- The linked-list design gives O(n) enablement and no duplicate-name handling policy beyond enabling every matching entry.
- Because the class exposes only query and registration behavior, debugging an unregistered dump name depends on external diagnostics rather than this interface.

## Test/Build Signals
- The simplicity of the API makes compile-time drift easy to detect; most failures would surface as missing constructor or static-method references.
- Runtime validation requires at least one real `Go_dump` instance plus an option path that enables and queries it.
- No test hooks exist in the header itself, so its health is inferred from successful dump option registration and use in integrated frontend runs.
