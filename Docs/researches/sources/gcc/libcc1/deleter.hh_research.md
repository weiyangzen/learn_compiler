# Research: sources/gcc/libcc1/deleter.hh

## Purpose
This header provides custom deleters and a `unique_ptr` alias for RPC-marshalled heap objects whose ownership crosses helper boundaries. It standardizes destruction for libcc1-owned arrays returned by unmarshalling code.

## Important APIs/Data Structures
- Primary template declaration `template<typename T> struct deleter;`.
- Specialization `deleter<char>` frees dynamically allocated strings with `delete[]`.
- Specialization `deleter<gcc_type_array>` frees nested `elements` then the wrapper object.
- Alias template `cc1_plugin::unique_ptr<T>` equals `std::unique_ptr<T, deleter<T>>`.

## Control Flow
1. Unmarshalling helpers allocate raw objects and array storage.
2. `argument_wrapper<T *>` or local temporary code stores the result in `unique_ptr<T>`.
3. On success, ownership may be released to the caller; on failure or scope exit, the deleter runs automatically.
4. Specialized deleters ensure compound RPC array objects free their nested allocations in the right order.

## Dependencies
- Depends on `<memory>`.
- References RPC interface types such as `gcc_type_array` supplied via headers included before this file in users like `marshall.hh`.

## Integration Points
- Used by `rpc.hh` pointer argument wrappers.
- Used by `marshall.cc` and `marshall-cp.hh` when constructing exception-safe temporary holders for array results.
- Forms part of the ownership contract for libcc1 API arrays returned to callers.

## Risks
- The header assumes the pointed-to types were allocated with `new`/`new[]`; mixed allocation strategies would be invalid.
- It only defines specializations for selected RPC payload types, so adding new pointer-returning types requires matching deleter support.
- The type declarations it depends on are not included here directly, so include order matters.

## Test/Build Signals
- Build signal: missing type declarations or duplicate deleter specializations cause immediate template compile errors.
- Runtime signal: unmarshalling failure paths in C and C++ array handling depend on these deleters to avoid leaks.
- There are no direct tests here; coverage is indirect through RPC argument and result decoding paths.
