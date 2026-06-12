# Research: sources/gcc/gcc/rust/util/fnv-hash.h

## Purpose
This header implements a small `Rust::Hash::FNV128` class for computing a 128-bit FNV-style hash. It appears intended as a lightweight internal hashing utility with explicit control over the 128-bit state split across two `uint64_t` words.

## Important APIs/Data Structures
- Constants:
  - `offset128Lower`, `offset128Higher`: initial offset basis halves.
  - `prime128Lower`, `prime128Shift`: multiplication parameters used during the update step.
- `class FNV128`
  - `FNV128()`: constructor that initializes state via `reset()`.
  - `reset()`: restores the internal two-word state to the offset basis.
  - `write(const unsigned char *in, size_t len)`: updates the hash over a byte sequence.
  - `sum(uint64_t *hi, uint64_t *lo) const`: exports the current high and low 64-bit words.
- Internal storage:
  - `uint64_t buf[2]`: state array, with `buf[0]` treated as high and `buf[1]` as low.

## Control Flow
`write` loops byte-by-byte. For each byte it:
1. Splits the low half and the low prime constant into 32-bit high/low pieces.
2. Performs manual partial products to emulate the high part of a 64-bit multiplication.
3. Derives a `multhi` carry/high product.
4. Computes `s1` as the low product and `s0` as the high word adjustment.
5. Updates the two-word state and XORs the incoming byte into the low word.

The algorithm is explicitly ported from Go's FNV implementation according to the comment, but adapted to a manual two-word arithmetic form.

## Dependencies
- `rust-system.h` for integer types and standard environment.
- No other project-local dependencies.

## Integration Points
- Can be used wherever the frontend needs stable non-cryptographic hashing over byte buffers, likely for mangling, memoization, or key generation.
- The simple `sum` API makes integration easy with callers that want raw 128-bit pieces rather than a formatted type.

## Risks
- The arithmetic is low-level and not self-validating; any mistake in carry handling or shift logic changes hash output globally.
- The expression `s0 += buf[1] << (prime128Shift + prime128Lower * buf[0]);` is unusual for an FNV implementation and worth scrutiny because it mixes a shift amount with state-dependent multiplication in a way that could overflow or behave unexpectedly.
- The interface only accepts raw byte buffers; callers are responsible for encoding and endianness choices before hashing.
- There is no finalization step or reference test vector in the file, so regressions would rely on external tests.

## Test/Build Signals
- Include guard is `RUST_FNV_HASH_H`.
- The implementation is header-only and should compile anywhere fixed-width integer support is available.
- Comments cite the Go implementation as the source, which provides an external reference point for verification.
- Good tests would compare known digests, verify `reset()`, incremental `write()` equivalence, and `sum()` stability.
