# Research: sources/gcc/gcc/mux-utils.h

## Purpose
This header provides `pointer_mux`, a compact tagged-pointer utility that stores one of two pointer types in a single machine pointer by using the low bit as the discriminator. It is intended as a space-efficient alternative to a tagged union when both pointee types have alignment greater than one and the "second" alternative is guaranteed non-null.

## Important APIs/Data Structures
- `template<typename T1, typename T2 = T1> class pointer_mux`: the single exported abstraction.
- Factory functions `first(T1 *)` and `second(T2 *)`: construct the first and second variants. `second` asserts non-null and encodes the tag by adding one to the pointer value.
- State query and accessors: `is_first()`, `is_second()`, `known_first()`, `known_second()`, `first_or_null()`, `second_or_null()`.
- Generic typed queries: `is_a<T>()`, `as_a<T>()`, and `dyn_cast<T>()` provide LLVM-style type-dispatch ergonomics when `T1` and `T2` are distinct and unambiguous.
- Storage field `char *m_ptr`: chosen instead of `uintptr_t` so the compiler can reason about nullability of the second alternative more effectively.

## Control Flow
This is a header-only utility, so its "flow" is per-method. Construction routes through either tagged factories or the templated constructor, which uses compile-time convertibility tests to decide whether an incoming pointer should be stored as first or second. The second alternative is encoded by incrementing the raw pointer by one byte.

Runtime queries then inspect the low bit of `m_ptr`. `is_first()` and `is_second()` are raw tag tests. The `known_*` accessors decode without checking and therefore assume the caller already proved the active alternative. The nullable accessors add the check and return `nullptr` for the inactive alternative. `second_or_null()` contains a documented micro-optimization that computes the decoded integer form before branching so loops can use fewer branches.

The templated `is_a`, `as_a`, and `dyn_cast` APIs rely on `static_assert` to reject ambiguous type requests at compile time. At runtime they simply map the requested type to either the first or second alternative and then do the corresponding tag check and cast.

## Dependencies
- Standard type traits: `std::enable_if`, `std::is_convertible`, and `std::nullptr_t`.
- GCC assertion support via `gcc_checking_assert`.
- Basic integer/pointer reinterpretation through `uintptr_t`.

## Integration Points
- Meant for inclusion by other GCC headers or implementation files that want compact ownership of "pointer to A or pointer to B" without an out-of-band tag.
- Especially useful where the second alternative being non-null enables simpler generated code for `dyn_cast`-style checks.
- The API mirrors familiar casting idioms, making it suitable for data structures that already expose `is_a`/`dyn_cast`-like interfaces.

## Risks
- Correctness depends on alignment assumptions. If either pointee type can legally have bit 0 set, tagging corrupts the pointer.
- The second alternative cannot represent null. Callers that forget this and try to encode nullable-second semantics will get assertion failures or undefined behavior in non-checking builds.
- `known_first()` and `known_second()` are unchecked reinterpret casts. Misusing them after the wrong predicate will produce invalid pointers immediately.
- The generic constructor and templated cast helpers rely on convertibility distinctions; unusual inheritance or aliasing patterns can make the requested type ambiguous and fail compilation.

## Test/Build Signals
- This file is header-only, so validation comes from compile-time template instantiation and checking-assert behavior rather than a dedicated pass.
- `static_assert` enforces ambiguous-type misuse at compile time, while `gcc_checking_assert` catches null or misaligned second-pointer construction in checking builds.
- The documented micro-optimization in `second_or_null()` suggests performance-sensitive users should verify generated code shape, not just functional correctness.
