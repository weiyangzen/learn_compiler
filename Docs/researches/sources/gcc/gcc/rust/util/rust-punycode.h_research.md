# Research: sources/gcc/gcc/rust/util/rust-punycode.h

## Purpose
This header declares the Rust frontend’s punycode encoder and its checking-only selftest entry point.

## Important APIs/data structures
- `tl::optional<std::string> encode_punycode(const Utf8String &src);`
- Under `CHECKING_P`:
  - `void selftest::rust_punycode_encode_test();`

## Control flow
- The header has no runtime logic, but its comment clarifies the contract: the returned string is ASCII-only and does not include the `xn--` prefix.

## Dependencies
- Includes `rust-unicode.h` and `optional.h`.

## Integration points
- Public interface for `rust-punycode.cc`.
- Can be used by name mangling or identifier normalization code that needs RFC 3492-style ASCII encoding.

## Risks
- The API name is general, but the comment makes clear it returns only the bare punycode payload; callers adding domain-style prefixes must do so themselves.

## Test/build signals
- Presence of a declared selftest hook is a positive signal even though the implementation lives in the `.cc` file.
