# Research: sources/cmake/Utilities/cmlibrhash/librhash/sha3.h

## Purpose
`sha3.h` declares the SHA-3 context and entry points for the vendored Keccak/SHA-3 implementation.

## Important APIs/Data Structures
- Defines digest sizes for SHA3-224/256/384/512 and constants for the maximum permutation and rate buffer sizes.
- `sha3_ctx` contains `hash[25]`, `message[24]`, `rest`, and `block_size`.
- Declares init functions for four SHA-3 widths, shared `rhash_sha3_update()`, and `rhash_sha3_final()`.
- When `USE_KECCAK` is defined, the header also aliases the init/update functions for Keccak naming and declares `rhash_keccak_final()`.

## Control Flow
- The contract is initialization by width, shared streaming updates, then width-specific output implied by `block_size`.
- Optional `USE_KECCAK` changes only finalization semantics, not absorption or permutation entry points.

## Dependencies
- Includes `ustd.h` for integer types and `size_t`.

## Integration Points
- The header is used directly by `sha3.c` and indirectly by the algorithm registry in LibRHash.
- The max-size constants make the implementation independent of heap allocation for all supported SHA-3 widths.

## Risks
- `rest` is dual-purpose state, so any external code that assumes it is only a byte count will be fragile.
- The optional Keccak aliases can create build-dependent API surfaces.

## Test/Build Signals
- Feature-matrix tests should distinguish plain SHA-3 builds from `USE_KECCAK` builds.
- The static buffer sizing is a portability asset, but it also means struct layout changes are ABI-relevant.
