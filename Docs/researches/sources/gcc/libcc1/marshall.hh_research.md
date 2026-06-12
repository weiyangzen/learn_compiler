# Research: sources/gcc/libcc1/marshall.hh

## Purpose
This header declares the generic marshalling interface for libcc1 RPC and provides template overloads for integral and enum payloads. It defines the common protocol integer type and the variadic helper used to serialize argument lists.

## Important APIs/Data Structures
- Protocol integer alias: `typedef unsigned long long protocol_int`.
- Core declarations:
  - `unmarshall_check`
  - `marshall_intlike`
  - `unmarshall_intlike`
  - array framing helpers
  - string and `gcc_type_array` codecs
- Template overloads:
  - `marshall(connection *, T scalar)` for integral-like values
  - `unmarshall(connection *, T *scalar)` for integrals
  - `unmarshall(connection *, T *e_val)` for enums
  - variadic `marshall(connection *, T1, T2, Arg...)`

## Control Flow
1. RPC helpers call these overloads based on argument or result type.
2. Scalar templates funnel into the integer wire encoding declared here and implemented in `marshall.cc`.
3. Enum and integral decoding both read a `protocol_int` and cast it to the destination type.
4. Variadic marshalling recursively serializes each argument in order.

## Dependencies
- Includes `<type_traits>` for SFINAE-based overload selection.
- Depends on `status.hh` and public interface types from `gcc-interface.h`.
- Uses forward declaration `class connection`; concrete transport behavior comes from `connection.hh`.

## Integration Points
- `rpc.hh` depends on these overloads to encode method names, argument counts, arguments, and results.
- `marshall-cp.hh` extends this interface with extra overloads.
- Both libcc1 peers rely on the exact overload set when instantiating callbacks from `.def` files.

## Risks
- The scalar marshaller is intentionally broad and can silently cast values through `unsigned long long`, so range truncation is possible for mismatched types.
- Include-order and overload-resolution mistakes can produce confusing template errors.
- The protocol exposes only a small set of markers, so new compound types must be carefully added to avoid ambiguity.

## Test/Build Signals
- Header-level build signal: template instantiation failures tend to appear widely because nearly every RPC method uses this API.
- Runtime signal: wrong marker or cast behavior becomes visible as reply decode failures in `rpc.hh`.
- Variadic recursion and enum/integer conversions are good low-level unit-test targets if isolated tests exist.
