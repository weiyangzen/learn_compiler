# Research: sources/gcc/gcc/rust/checks/errors/borrowck/polonius/rust-polonius.cc

## Purpose
- Implements the C-callable C++ helper functions that Rust uses to allocate and populate `FFIVector` wrappers.
- Serves as the minimal glue layer that lets Rust construct C++-owned result containers without depending on C++ templates directly.

## Important APIs/Data Structures
- `FFIVector__new()` allocates `FFIVector<size_t>`.
- `FFIVector__new_vec_pair()` allocates `FFIVectorPair`.
- `FFIVector__new_vec_triple()` allocates `FFIVectorTriple`.
- `FFIVector__push`, `FFIVector__push_vec_pair`, and `FFIVector__push_vec_triple` append elements into those wrappers.

## Control Flow
- Each function is a thin forwarding wrapper:
- allocate by calling the static `make_new()` helper on the relevant `FFIVector` specialization,
- or mutate by forwarding to `vector->push(...)`.
- There is no additional validation, transformation, or ownership logic.

## Dependencies
- Includes `rust-polonius.h`, which transitively brings in the FFI type declarations from `rust-polonius-ffi.h`.

## Integration Points
- Rust `src/lib.rs` declares these functions in an `extern "C"` block and calls them while serializing Polonius output.
- The functions define the only direct Rust-to-C++ mutation path in this subset.

## Risks
- The file allocates with `new` and exposes raw pointers across the FFI boundary; ownership and cleanup policy are not expressed here.
- Because the wrappers are so thin, any ABI mismatch in template layout or name mangling will surface only during link or runtime integration.
- Lack of null checks assumes Rust never calls these helpers with invalid vector pointers.

## Test/Build Signals
- Successful linkage between the Rust static library and GCC C++ objects is the key build signal for this file.
- Minimal logic lowers bug surface, but also means there are few local assertions to catch misuse.
