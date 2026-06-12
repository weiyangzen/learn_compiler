# Research: sources/gcc/gcc/rust/ast/rust-fmt.h

## Purpose

This header defines the C++ side of the Rust format-string parser FFI boundary. It provides small ABI-stable data structures that mirror Rust-side tagged unions, a vector wrapper for Rust-owned allocations, and the public `Rust::Fmt::Pieces` wrapper used to collect parsed format pieces from a source string.

## Important APIs/Data Structures

- `ffi::rust_ffi_alloc(...)` / `ffi::rust_ffi_dealloc(...)`
  Extern allocation hooks used by the FFI containers.
- `template <typename T> class FFIVec`
  Minimal Rust-compatible vector wrapper storing `data`, `len`, and `cap`, with move-only ownership and deallocation through `rust_ffi_dealloc`.
- `template <typename T> class FFIOpt`
  Tagged-union optional wrapper designed to match Rust's "really tagged unions" layout expectations for standard-layout types.
- `struct RustHamster`
  Borrowed string view represented as `const char *` plus `size_t len`, with conversion back to `std::string`.
- Formatting model types:
  - `Alignment`
  - `DebugHex`
  - `Sign`
  - `Position`
  - `InnerSpan`
  - `Count`
  - `FormatSpec`
  - `Argument`
  - `Piece`
  - `ParseMode`
- FFI parser entry points:
  - `FFIVec<Piece> collect_pieces(RustHamster input, bool append_newline, ParseMode parse_mode)`
  - `FFIVec<Piece> clone_pieces(const FFIVec<Piece> &)`
- `struct Pieces`
  High-level C++ handle that stores the backing source string together with the returned `FFIVec<Piece>` so borrowed spans inside parsed pieces remain valid.

The most important design constraint in the file is memory ownership across the Rust/C++ boundary: `Pieces` preserves the original string because many returned `RustHamster` values point into that storage.

## Control Flow

The header defines a thin collection flow:

1. A caller prepares a source `std::string`.
2. `Pieces::collect(...)` is called from the implementation file.
3. The string is wrapped as `ffi::RustHamster`.
4. The Rust-side parser returns `FFIVec<ffi::Piece>`.
5. `Pieces` stores both the string and piece vector in a shared backing object so copied `Pieces` instances still keep the borrowed string alive.

At the lower level:

- `FFIVec` owns Rust-allocated contiguous storage and frees it in its destructor if `cap != 0`.
- `FFIOpt` uses a discriminated union to expose optional fields in ABI-friendly form.
- Consumers inspect `Piece::tag` and then decode either a literal string segment or a formatted argument description.

## Dependencies

- `rust-system.h`
  Supplies system and utility infrastructure, including `rust_assert`.
- `optional.h`
  Provides `tl::optional`.
- GCC diagnostic pragma:
  `#pragma GCC diagnostic warning "-Warray-bounds"`
  Added as a local build signal tied to bootstrap issues noted by the in-file PR reference.

The file also depends on standard layout guarantees, placement new, move semantics, and ABI compatibility with a Rust implementation on the other side of the extern declarations.

## Integration Points

- The Rust parser implementation is external to this header but must honor the exact layouts of `FFIVec`, `FFIOpt`, `Position`, `Count`, `FormatSpec`, `Argument`, and `Piece`.
- C++ diagnostic or AST-building code can consume `Pieces` without dealing directly with raw FFI allocations.
- `ParseMode` shows at least two parser contexts are supported: normal formatting and inline assembly formatting.

This file is effectively a contract file between GCC Rust frontend C++ code and Rust-authored parsing logic.

## Risks

- `FFIVec::operator[]` asserts `idx <= len` rather than `idx < len`, which permits a one-past-end index in assertion-enabled builds and leaves undefined behavior in release builds if misused.
- `FFIVec` frees raw storage but does not run element destructors, so it is only safe if the Rust side allocates trivially destructible payload layouts or owns destruction semantics entirely.
- `FFIVec` uses `(T *) alignof(T)` as a sentinel for empty state. That is unusual and safe only because empty vectors must never be dereferenced.
- `FFIOpt` assumes exact tagged-union layout compatibility with the Rust side. Any mismatch in padding, alignment, or tag values would corrupt decoding silently.
- `RustHamster` is a borrowed view, not an owning string. Any consumer that outlives the backing storage without using `Pieces`-style retention will create dangling references.

## Test/Build Signals

- The explicit template instantiation `template class FFIVec<Piece>;` exists to satisfy compiler completeness requirements around FFI returns, which is a build-maintenance signal.
- The PR comment and diagnostic pragma indicate this code has already been sensitive to compiler warnings and bootstrap behavior.
- Good local tests would validate round-tripping of representative format strings into `Piece` sequences, plus lifetime tests that copied `Pieces` objects keep literal/identifier spans valid.
- ABI compatibility is the primary correctness axis here; build-only success is not enough without cross-language layout tests.
