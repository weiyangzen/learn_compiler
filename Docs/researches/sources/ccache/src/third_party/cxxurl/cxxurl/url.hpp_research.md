# Research: sources/ccache/src/third_party/cxxurl/cxxurl/url.hpp

## Purpose
This header defines the public `Url` class for constructing, mutating, parsing, and printing URLs. It exposes a lazy-parsing object model where callers can either start from a raw URL string or build component state incrementally.

## Important APIs/Data Structures
- Exception types:
  - `Url::parse_error` for invalid input or invalid component assignment
  - `Url::build_error` for impossible serialization states
- Core object API:
  - constructors from default, copy/move, and `std::string`
  - `str()` getter/setter for full-URL round-tripping
  - component getters/setters: `scheme`, `user_info`, `host`, `port`, `path`, `fragment`
  - `clear()`
- Query model:
  - nested `KeyVal` class with `key()`, `val()`, setters, equality, swap, and stream output
  - `typedef std::vector<KeyVal> Query`
  - query accessors and mutators: `query()`, `query(size_t)`, `set_query()`, `set_query(size_t)`, `set_query(const Query&)`, `add_query(...)`
- Internal lifecycle methods:
  - `assign`
  - `build_url`
  - `parse_url`
  - `lazy_parse`

## Control Flow
- The class is designed around deferred parsing:
  - constructing from a URL string sets `m_parse=false` and `m_built=false`
  - getters call `lazy_parse()` before returning fields
  - mutating query accessors also force parse and clear the built state
- Serialization is likewise deferred:
  - `str() const` checks `m_built` and calls `build_url()` when needed
- Copy/move assignment routes through private `assign` helpers instead of compiler defaults, which suggests the parse/build flags and stored URL string require controlled synchronization.

## Dependencies
- Standard library only: vectors, utility, exceptions, fixed-width integers, streams, and strings.
- The implementation is externalized to `url.cpp`; this header alone does not provide parsing/building logic.

## Integration Points
- Consumers include this header through the `dep_cxxurl` include path exported by CMake.
- `operator<<` delegates to `output`, making the type directly loggable in stream-based code.
- Query mutation APIs expose internal storage by reference, so integrating code can directly edit vector entries and then rely on later rebuild.
- `host(const std::string&, uint8_t ip_v=0)` exposes a policy hook for host interpretation that downstream callers must understand to use IPvFuture-style values correctly.

## Risks
- Returning mutable references from `set_query()` and `set_query(size_t)` gives callers direct access to invariants without validation until rebuild time.
- The lazy parse/build flags are mutable state on a logically value-like object, so thread-safety is not implied.
- `Query` is a plain vector, so duplicate keys, ordering, and empty values are all permitted; callers must define their own semantics.
- Because this header inlines many short mutators and accessors, ABI and exception behavior are tightly coupled to the implementation contract in `url.cpp`.

## Test/Build Signals
- The API surface implies tests should cover:
  - string construction versus component construction
  - lazy getter parsing
  - query mutation through both vector references and `add_query` helpers
  - copy/move preservation of parse/build state
  - stream output formatting
- No compile-time feature flags or conditional APIs appear here; build variability is low compared with the fmt headers.
