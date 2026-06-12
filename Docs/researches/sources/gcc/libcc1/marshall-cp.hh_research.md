# Research: sources/gcc/libcc1/marshall-cp.hh

## Purpose
This header extends the generic libcc1 marshalling layer with C++-specific array payloads. It defines serialization, deserialization, and ownership cleanup for virtual base arrays, template argument arrays, and function argument arrays.

## Important APIs/Data Structures
- Deleter specializations:
  - `deleter<gcc_vbase_array>`
  - `deleter<gcc_cp_template_args>`
  - `deleter<gcc_cp_function_args>`
- Marshall/unmarshall overloads for:
  - `const gcc_vbase_array *`
  - `gcc_vbase_array **`
  - `const gcc_cp_template_args *`
  - `gcc_cp_template_args **`
  - `const gcc_cp_function_args *`
  - `gcc_cp_function_args **`
- Uses array markers `'v'`, `'t'`, and `'d'`.

## Control Flow
1. Marshallers write an array marker and element count, using `(size_t)-1` as the null sentinel.
2. If the payload is non-null, they serialize the underlying arrays in the fixed order expected by the peer.
3. Unmarshallers read the marker and length, return `NULL` for the sentinel case, or allocate wrapper objects plus nested arrays.
4. Temporary ownership is held in `cc1_plugin::unique_ptr` so failures during partial decode clean up automatically.

## Dependencies
- Builds on generic helpers from `marshall.hh`.
- Uses public C++ front-end interface types from `gcc-cp-interface.h`.
- Depends on `deleter.hh` for the `unique_ptr` alias and deleter customization.

## Integration Points
- Used by `libcp1.cc`, `libcp1plugin.cc`, and any RPC signature in `gcc-cp-fe.def` that transmits these compound types.
- Complements the generic array support in `marshall.cc`.

## Risks
- Wire compatibility depends on the sender and receiver agreeing on exact field order and element widths.
- Large counts are trusted once received; there is no explicit overflow or resource-usage guard here.
- Comments mention older naming (`virtualp`) that no longer matches the exact fields, which hints at historical churn.

## Test/Build Signals
- Build signal: this header is required anywhere C++-specific RPC signatures are instantiated.
- Runtime signal: template-heavy and inheritance-heavy remote C++ operations depend on these array codecs.
- Failure paths are partially validated by the RAII cleanup pattern, but semantic compatibility requires end-to-end RPC tests.
