# Research: sources/gcc/libcc1/marshall.cc

## Purpose
This file implements the concrete byte-level encoding and decoding routines used by libcc1 RPC. It covers integer-like values, strings, generic array framing, and the `gcc_type_array` compound payload.

## Important APIs/Data Structures
- Integer helpers:
  - `unmarshall_check`
  - `marshall_intlike`
  - `unmarshall_intlike`
- String helpers:
  - `marshall(connection *, const char *)`
  - `unmarshall(connection *, char **)`
- Generic array framing:
  - `marshall_array_start`
  - `marshall_array_elmts`
  - `unmarshall_array_start`
  - `unmarshall_array_elmts`
- `gcc_type_array` codecs using marker `'a'`.

## Control Flow
1. Scalars are encoded with an `'i'` marker followed by an `unsigned long long`.
2. Strings are encoded with an `'s'` marker, length, and raw bytes, with `-1ULL` meaning null.
3. Arrays are framed by a type-specific marker plus element count, again using all-ones as the null sentinel.
4. Unmarshallers validate the marker first, then allocate result storage, populate it with `get`, and hand ownership to the caller.
5. Failure at any step returns `FAIL`; partially allocated `gcc_type_array` results are protected by RAII during decode.

## Dependencies
- Depends on `connection.hh` for byte transport and `rpc.hh`/`marshall.hh` for declarations.
- Uses `<new>` and `<string.h>` for allocation and string length.
- Relies on `deleter.hh` indirectly through `unique_ptr`.

## Integration Points
- This is the shared serialization backend for both GDB-side and plugin-side libcc1/libcp1 code.
- `rpc.hh` composes these functions into full query and reply packets.
- `marshall-cp.hh` builds additional C++-specific codecs on top of the array framing helpers here.

## Risks
- The wire format is ad hoc and unversioned at the field level; compatibility is enforced only by the higher-level handshake version.
- The implementation treats allocation failure and transport failure identically as `FAIL`.
- No endian conversion is performed, so this protocol assumes both endpoints are in the same process architecture family.

## Test/Build Signals
- Strong build signal: many templates in `marshall.hh` and `rpc.hh` instantiate these functions.
- Runtime signal: every nontrivial libcc1 RPC uses these codecs.
- String and array edge cases, especially null sentinels and partial reads, are natural integration-test targets.
