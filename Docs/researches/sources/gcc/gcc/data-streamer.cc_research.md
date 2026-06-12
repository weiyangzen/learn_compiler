# Research: sources/gcc/gcc/data-streamer.cc

## Purpose
`data-streamer.cc` provides format-neutral packing and unpacking helpers shared by GCC's streaming code. Its scope is small and focused: variable-length integer coding, `REAL_VALUE_TYPE` bit-packing, and accelerator-specific handling of streamed `poly_int` coefficient counts.

## Important APIs/data structures
- `bp_pack_var_len_unsigned` / `bp_unpack_var_len_unsigned`: 4-bit-chunk unsigned encoding using 3 payload bits plus a continuation bit.
- `bp_pack_var_len_int` / `bp_unpack_var_len_int`: signed variant with sign extension logic similar to SLEB, but expressed in 4-bit half-bytes.
- `bp_pack_real_value` / `bp_unpack_real_value`: serialize `REAL_VALUE_TYPE` fields into/from `bitpack_d`.
- `bitpack_d`: shared packing cursor defined in `data-streamer.h`.
- `host_num_poly_int_coeffs`: accelerator-only global used when host and consumer disagree on `NUM_POLY_INT_COEFFS`.

## Control flow
Each packer iteratively emits fixed-size fragments into a `bitpack_d` until the remaining value is fully represented. Unsigned packing strips 3 bits per step and sets bit 3 when more fragments follow. Signed packing shifts arithmetically and stops only when the remaining bits match the sign bit already emitted. The unpackers mirror that loop, accumulating 3-bit payload chunks until a fragment arrives without the continuation bit. `bp_unpack_var_len_int` then performs explicit sign extension when the final payload chunk carries the sign bit.

`bp_pack_real_value` and `bp_unpack_real_value` walk the structural fields of `REAL_VALUE_TYPE`: class, decimal/sign/signalling/canonical bits, exponent, and significand limbs. The unpack path zeroes the destination first so subsequent bitwise comparisons are stable.

## Dependencies
- Includes `data-streamer.h` for `bitpack_d` and declarations.
- Pulls in GCC front- and middle-end types via `backend.h`, `tree.h`, `gimple.h`, `cgraph.h`.
- Uses `REAL_VALUE_TYPE` layout constants such as `EXP_BITS` and `SIGSZ`.

## Integration points
- Called by `data-streamer-out.cc` and the corresponding reader side when encoding integers, strings-by-index, floating bounds, and bit-packed metadata.
- `host_num_poly_int_coeffs` cooperates with `poly_int_read_common` in `data-streamer.h` for offloading/accelerator builds.
- Any LTO record format that relies on compact integer payloads depends on these routines remaining stable.

## Risks
- The custom 4-bit varint format is nonstandard; reader and writer drift would silently corrupt streams.
- Signed packing assumes arithmetic right shift semantics on `HOST_WIDE_INT`, which GCC relies on here.
- `REAL_VALUE_TYPE` serialization is tightly coupled to internal layout; structural changes require coordinated format updates.
- Under `ACCEL_COMPILER`, failing to initialize `host_num_poly_int_coeffs` correctly would break `poly_int` reconstruction.

## Test/build signals
- No standalone tests are present in this file.
- Safety signals come from deterministic reader/writer symmetry and assertions elsewhere in the streaming layer.
- Build coverage is indirect through LTO, streaming, and offloading paths that exercise varint and real-value serialization.
