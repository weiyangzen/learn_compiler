# Research: sources/gcc/gcc/libgdiagnostics++.h

## Purpose
`libgdiagnostics++.h` provides a header-only C++ wrapper around the C API in `libgdiagnostics.h`. It converts the raw opaque-handle interface into lightweight RAII and convenience classes while keeping ownership rules explicit enough to map onto the underlying C functions.

## Important APIs and Data Structures
- Namespace `libgdiagnostics` with wrapper classes:
  - `manager`, `diagnostic`, `group`
  - `file`, `physical_location`, `logical_location`
  - `execution_path`
  - `graph`, `node`, `edge`
  - `text_sink`
  - `message_buffer`
- Ownership-sensitive wrappers:
  - `manager`, `execution_path`, `graph`, `message_buffer` own resources conditionally and release them in destructors.
  - `file`, `physical_location`, `logical_location`, `node`, `edge`, and `text_sink` are mostly borrowed-handle wrappers.
- Convenience API mirrors the C layer almost one-for-one, with overloads for plain strings vs `message_buffer &&`.
- `group` is RAII for `diagnostic_manager_begin_group`/`diagnostic_manager_end_group`.

## Control Flow
Typical use is: construct a `manager`, attach sinks, create files and locations, begin a `diagnostic`, add metadata/locations/fix-its/paths/graphs, and finish it. The wrappers mostly inline directly to the C API, so there is little independent control flow in this header beyond ownership transfer.

Move-only resource wrappers are important. `message_buffer`, `execution_path`, and `graph` disable copying and transfer their inner pointers on move. Methods such as `finish_via_msg_buf`, `add_event_via_msg_buf`, `take_execution_path`, `take_graph`, and `set_description(message_buffer &&)` null out the moved-from wrapper before passing the raw pointer to the C API, preventing double-free on destructor.

## Dependencies
- Directly depends on `libgdiagnostics.h`.
- Uses C++ features such as constructors, move semantics, destructors, and inline methods.
- Relies on the ABI feature macros exposed by the C header for newer functionality, though this header itself assumes those declarations are available.

## Integration Points
- Intended for C++ clients that want to emit diagnostics without manually tracking raw pointers and paired release calls.
- Preserves compatibility with the underlying C ABI, so users can intermix C and C++ layers if necessary by accessing `m_inner`.
- The wrapper tracks new ABI additions such as graphs, message buffers, and debug physical-location controls, so it evolves with the C API surface.

## Risks
- Many wrappers expose `m_inner` publicly, so users can bypass RAII guarantees or create aliasing/ownership mistakes.
- Some wrappers accept borrowed handles and some own them; the distinction is encoded by constructor usage and `m_owned`, which is easy to misuse if a client manually constructs wrappers around raw pointers.
- Inline implementations mean ABI mismatches between header and library versions can surface subtly if a client compiles against one revision and links against another.

## Test/Build Signals
- Because the header is largely inline, compile-time coverage is strong: missing C entrypoints or signature drift will break client builds quickly.
- Runtime tests should stress move semantics and ownership transfer for `message_buffer`, `execution_path`, `graph`, and `manager`.
- The success signal for wrapper fidelity is that all observable behavior matches the underlying C API, especially sink lifetime, diagnostic finish semantics, and resource release on scope exit.
