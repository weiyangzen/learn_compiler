# Research: sources/gcc/gcc/array-traits.h

## Purpose
Defines generic traits for treating scalars and fixed-size C arrays uniformly as array-like sequences. The abstraction gives callers a compile-time `element_type`, a constant-size flag, and `base`/`size` accessors without needing overload sets for scalars versus arrays.

## Important APIs/data structures
- `template<typename T, T zero = T (0)> struct scalar_array_traits`
  - `typedef T element_type`
  - `static const bool has_constant_size = true`
  - `static const size_t constant_size = 1`
  - `static const T *base (const T &x)`
  - `static size_t size (const T &)`
- `template<typename T> struct array_traits : scalar_array_traits<T> {}`
- Partial specialization `template<typename T, size_t N> struct array_traits<T[N]>`
  - `typedef T element_type`
  - `has_constant_size = true`
  - `constant_size = N`
  - `base (const T (&x)[N])`
  - `size (const T (&)[N])`

## Control flow
This is purely compile-time and accessor-level code:
1. Template selection chooses either scalar behavior or fixed-array behavior.
2. `base` returns the address of the scalar or the array decay pointer.
3. `size` returns `1` for scalars or `N` for fixed arrays.

There is no dynamic branching.

## Dependencies
- No local includes in this header
- Assumes `size_t` is available from transitive includes in users
- Works with plain value types and C arrays

## Integration points
- Useful for generic helper code that wants to iterate over homogeneous storage without specializing manually
- The default `array_traits<T>` inheriting from `scalar_array_traits<T>` makes scalars participate in the same interface as arrays

## Risks
- The unused template parameter `zero` in `scalar_array_traits` suggests compatibility with callers that may expect a configurable zero value, but this file itself does not use it
- No support is provided for dynamically sized containers, pointers, or array-like classes; callers must not overgeneralize the trait name
- Lack of direct includes means the header depends on include-order hygiene for `size_t`

## Test/build signals
- Very small template header guarded by `GCC_ARRAY_TRAITS_H`
- Low algorithmic risk; failures would likely be template-instantiation or include-order issues
- Because behavior is constexpr-like but not marked `constexpr`, usage is straightforward but somewhat older-style
