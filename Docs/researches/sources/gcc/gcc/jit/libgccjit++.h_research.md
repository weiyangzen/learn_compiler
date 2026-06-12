# Research: sources/gcc/gcc/jit/libgccjit++.h

## Purpose
`libgccjit++.h` provides the header-only C++ wrapper API for libgccjit. It wraps the C API in lightweight value types, inline convenience methods, overloaded operators, and exception-based null checking so C++ callers can build JIT IR more ergonomically without introducing a separate compiled library layer.

## Important APIs/Data Structures
- Wrapper classes mirror major C API concepts:
  - `context`, `object`, `location`, `field`, `type`, `struct_`, `function`, `block`, `rvalue`, `lvalue`, `param`, `case_`, `extended_asm`
  - timer helpers `timer` and `auto_time`
  - exception marker `error`
- `object` is the common base for wrappers over `gcc_jit_object *`; it exposes `get_context()` and `get_debug_string()`.
- `context` wraps acquisition/release, compile/compile_to_file, dump hooks, option setters, entity creation, control-flow construction, global/ctor creation, timer integration, and top-level asm.
- `type` adds modifier helpers (`get_pointer`, `get_const`, `get_volatile`, `get_aligned`, `get_vector`, `get_restrict`) plus `zero()` and `one()`.
- `function` and `block` provide builder-style APIs for locals, blocks, statements, terminators, and convenience call creation.
- `rvalue` and `lvalue` add field access, dereference, cast, address, array indexing, and global-initializer helpers.
- `extended_asm` exposes fluent mutators for flags, operands, and clobbers.
- Overloaded C++ operators map to JIT expression builders for unary ops, binary ops, comparisons, dereference, and `function::operator()`.
- `namespace version` exposes inline wrappers around `gcc_jit_version_*`.

## Control Flow
The wrapper is almost entirely pass-through. Construction of a wrapper from a raw C pointer immediately throws `error` if the pointer is null, which is the primary control-flow difference from the C API. After that, most methods convert wrapper objects back to their raw inner pointers and invoke the corresponding `gcc_jit_*` function inline. Some convenience flows allocate temporary `std::vector` storage and reinterpret it as raw pointer arrays before dispatch, especially for functions like `new_struct_type`, `new_function`, `new_call`, `new_rvalue` for vectors, switch cases, and asm-goto block lists. The timer helper `auto_time` adds RAII control flow by pushing a timer item in the constructor and popping it in the destructor.

## Dependencies
- Public C API header `libgccjit.h`.
- C++ standard library headers `limits`, `ostream`, `vector`, and `string` via transitive use.
- Requires callers to compile as C++ and accept exception-based error signaling through `throw error()`.

## Integration Points
- This is the public C++ facade over the C libgccjit ABI; every meaningful operation maps directly to a `gcc_jit_*` entry point.
- The wrapper relies on layout assumptions when it reinterprets `std::vector<wrapper>` storage as arrays of underlying raw pointers. That is an intentional integration trick between wrapper representation and the C API.
- `timer` and `auto_time` integrate with libgccjit’s timing subsystem rather than inventing a separate C++ timing layer.
- `version` surfaces library version metadata directly from the C API.

## Risks
- The wrapper representation is intentionally thin, and several methods rely on `reinterpret_cast` from wrapper vectors to raw-pointer arrays. That assumes wrapper objects are layout-compatible with a single pointer field, which is efficient but fragile if class layout changes.
- Error reporting is minimal: null returns become `throw error()` without message content.
- Lifetime management remains manual for resources like `context` and `timer`; the wrapper does not provide full RAII for all objects because `release()` must still be called explicitly.
- Operator overloading improves ergonomics but can obscure the fact that these operations create JIT IR nodes rather than execute immediately.

## Test/Build Signals
- Because the entire API is inline, any wrapper breakage shows up quickly as compile errors or ABI mismatches in client code.
- Good functional signals include successful wrapper-based IR construction, correct exception throwing on null C API returns, and correct behavior of vector-based convenience builders.
- The presence of `version::*` wrappers and timer RAII helpers gives small surface areas for smoke tests independent of full code generation.
