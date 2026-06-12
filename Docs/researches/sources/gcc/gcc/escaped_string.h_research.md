# Research: sources/gcc/gcc/escaped_string.h

## Purpose
`escaped_string.h` declares a tiny RAII-style helper class for converting a raw C string that may contain control characters into an escaped representation suitable for diagnostics or textual output.

## Important APIs/data structures
- The only type is `class escaped_string`.
- Public API consists of the default constructor, destructor, implicit conversion operator `operator const char *() const`, and the mutating `escape (const char *)` method.
- Private state is `char *m_str` and `bool m_owned`.
- Copy construction and assignment are declared privately and effectively disabled, preventing accidental ownership duplication.

## Control flow
- Construction initializes the object to a non-owning, null-string state.
- Destruction frees `m_str` only when `m_owned` is true, so the class can represent both borrowed and owned string storage.
- Callers are expected to invoke `escape` before reading the object through the implicit `const char *` conversion.
- The actual escaping algorithm is not present in the allowed file list, so this header documents the contract and ownership model rather than the transformation details.

## Dependencies
- The header includes `<cstdlib>` solely for `free`.
- It otherwise depends only on basic C++ language support and does not reference other GCC-specific types.

## Integration points
- This class is suitable for diagnostics or reporting code that needs a lightweight wrapper around escaped string generation without exposing manual allocation/free logic to callers.
- The implicit `const char *` conversion suggests it is designed to plug directly into existing C-style formatting or output APIs.

## Risks
- The implicit conversion operator makes the type easy to use but also easy to misuse if callers assume `m_str` is always non-null.
- Ownership is manual and binary. Correctness depends on `escape` setting `m_owned` and `m_str` consistently; that implementation is not visible in this subset.
- Copy operations are suppressed using an older private-declaration idiom rather than modern `= delete`, which is fine for GCC code style but less explicit to contemporary readers.

## Test/build signals
- There are no tests in this header.
- The small API surface means compile-time integration is simple, but runtime confidence depends entirely on the out-of-line `escape` implementation, which is outside the permitted file set here.
