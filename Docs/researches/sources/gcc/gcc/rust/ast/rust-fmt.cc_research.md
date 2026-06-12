# Research: sources/gcc/gcc/rust/ast/rust-fmt.cc

## Purpose

This file provides the small amount of executable C++ logic around the format-parser FFI layer. It converts borrowed Rust-style strings back into `std::string` and implements the single high-level collection helper that turns a source string into shared `Pieces`.

## Important APIs/Data Structures

- `std::string ffi::RustHamster::to_string() const`
  Reconstructs a C++ string from the borrowed `ptr`/`len` pair.
- `Pieces Pieces::collect(const std::string &to_parse, bool append_newline, ffi::ParseMode parse_mode)`
  Public constructor-like helper that packages the original string with the parsed `ffi::FFIVec<ffi::Piece>` result.

The implementation depends on `Pieces` storing a `shared_ptr<pair<string, FFIVec<Piece>>>` so the returned parse pieces can safely keep pointers into the original string.

## Control Flow

`Pieces::collect(...)` executes in a compact sequence:

1. Construct a `Pieces` object with a copy of the input string and an initially empty `FFIVec<Piece>`.
2. Wrap the stored string as `ffi::RustHamster`.
3. Call the extern FFI parser `ffi::collect_pieces(...)`.
4. Store the returned vector into `ret.data->second`.
5. Return the populated `Pieces` wrapper by value.

`RustHamster::to_string()` is a direct conversion helper: it copies `len` bytes from `ptr` into a new `std::string`.

## Dependencies

- `rust-fmt.h`
  Provides `RustHamster`, `Pieces`, `FFIVec`, `Piece`, and `ParseMode`.
- `rust-diagnostics.h`
  Included here, likely to align this translation unit with frontend diagnostic support, though the shown functions do not emit diagnostics directly.
- External Rust-side FFI function:
  `ffi::collect_pieces(...)`

This file is intentionally thin and delegates all actual parsing to the external FFI implementation.

## Integration Points

- Upstream callers interact with `Pieces::collect(...)` instead of constructing FFI state manually.
- Downstream consumers read `Pieces::get_pieces()` from the wrapper returned here.
- The file is the handoff point between frontend C++ code and the Rust formatting parser implementation selected by `ffi::ParseMode`.

## Risks

- `Pieces::collect(...)` copies the input string into internal storage unconditionally. That is correct for lifetime safety, but repeated large-format parsing may carry nontrivial allocation cost.
- The function assumes `ffi::collect_pieces(...)` returns a valid `FFIVec<Piece>` whose internal borrowed references target the stored string, not the caller's original temporary buffer.
- No error reporting or validation occurs locally. If the FFI parser signals failure through malformed output rather than diagnostics or an error channel, this layer will not detect it.

## Test/Build Signals

- The file exposes only two tiny behaviors, so focused unit coverage is feasible: `RustHamster::to_string()` byte-for-byte conversion and `Pieces::collect(...)` lifetime retention of parsed spans.
- There are no local assertions, branch-heavy paths, or diagnostics in this implementation, so most verification burden sits on integration tests with the actual FFI parser.
- Build breakage would likely come from signature drift in `rust-fmt.h` or the extern `collect_pieces` definition rather than from logic inside this file.
