# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_blake2.h

## Purpose
`archive_blake2.h` vendors the reference BLAKE2 API declarations used by libarchive. It defines constants, packed parameter blocks, streaming state structures, and function prototypes for sequential, parallel, keyed, and extensible-output BLAKE2 variants.

## Important APIs/Data Structures
- Constants for `BLAKE2S_*` and `BLAKE2B_*` sizes.
- Stateful contexts:
  `blake2s_state`, `blake2b_state`, `blake2sp_state`, `blake2bp_state`, `blake2xs_state`, `blake2xb_state`.
- Packed parameter blocks:
  `blake2s_param`, `blake2b_param`.
- Streaming APIs:
  `blake2s_init*`, `blake2s_update`, `blake2s_final`;
  analogous `blake2b`, `blake2sp`, `blake2bp`, `blake2xs`, `blake2xb`.
- One-shot APIs:
  `blake2s()`, `blake2b()`, `blake2sp()`, `blake2bp()`, `blake2xs()`, `blake2xb()`, and alias `blake2()`.
- Compile-time packing checks:
  `BLAKE2_DUMMY_1` and `BLAKE2_DUMMY_2` enforce exact packed parameter sizes.

## Control Flow
This header only defines data layout and callable entry points. Intended runtime flow is init -> zero or more updates -> final, with special init variants for keyed hashing or parameterized tree hashing. The tree-hash state structures (`sp`, `bp`, `xs`, `xb`) indicate multi-stage flows where leaf and root states cooperate.

## Dependencies
- Standard-only: `stddef.h`, `stdint.h`.
- Uses `BLAKE2_PACKED` with compiler-specific packing pragmas/attributes.
- C++ compatibility is handled with `extern "C"`.

## Integration Points
- `archive_blake2s_ref.c` and `archive_blake2sp_ref.c` in this subset implement part of this API.
- Any libarchive module needing BLAKE2 digests can target these stable prototypes without depending on external crypto libraries.

## Risks
- Packed parameter structs are layout-sensitive; compiler packing bugs or accidental field changes would silently corrupt hash setup.
- Multiple state variants increase the chance of mismatched output lengths or misuse of keyed vs unkeyed initialization.

## Test/Build Signals
- Compile-time division-by-zero style assertions catch incorrect struct padding.
- The header is standalone and portable, which is a strong signal that the implementation is meant to compile without external BLAKE2 dependencies.
