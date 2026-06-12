# Research: sources/gcc/gcc/diagnostics/lazy-paths.h

## Purpose
`lazy-paths.h` declares `diagnostics::paths::lazy_path`, a convenience base class for deferred execution-path creation in diagnostics.

## Important APIs/Data Structures
- `class lazy_path : public path` overrides the core `path` query methods and exposes `generated_p()` for observability.
- The protected constructor forwards a `logical_locations::manager` reference to the base `path`.
- Subclasses provide `std::unique_ptr<path> make_inner_path() const`.
- The private mutable member `m_inner_path` stores the realized concrete path once created.

## Control Flow
Consumers instantiate a subclass with trivial state, attach it to a `rich_location`, and then let the diagnostics pipeline query it normally. The first query triggers `lazily_generate_path`, after which all further virtual dispatch is delegated to the cached inner path.

## Dependencies
The header depends on `diagnostics/paths.h` and therefore on the path, event, thread, and logical-location abstractions defined there.

## Integration Points
It is a drop-in replacement for any `paths::path` producer that wants to defer work until sinks actually need the path. This is particularly relevant for warnings gated by option state.

## Risks
- Because `make_inner_path` is pure virtual and private to subclasses, lifetime/ownership bugs in subclass state can surface only at first use.
- The lazy state transition is hidden behind const methods, so callers may not realize a seemingly read-only query allocates and performs analysis.

## Test/Build Signals
The implementation selftests in `lazy-paths.cc` exercise the contract. Build success mainly confirms that the declared overrides match the evolving `paths::path` interface.
