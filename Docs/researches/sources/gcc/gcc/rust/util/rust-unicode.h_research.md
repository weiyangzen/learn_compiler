# Research: sources/gcc/gcc/rust/util/rust-unicode.h

## Purpose
This header defines the public Unicode utility surface for the GCC Rust frontend. It exposes a small UTF-8 string wrapper, NFC normalization entry points, and Unicode character-property predicates while hiding the table-driven implementation in `rust-unicode.cc`.

## Important APIs/data structures
- `class Utf8String` stores parsed UTF-8 as `std::vector<Codepoint> chars`.
- `Utf8String::make_utf8_string` validates and decodes a raw `std::string` using `BufferInputSource::get_chars()` and returns `tl::optional<Utf8String>`.
- `Utf8String::as_string` serializes stored `Codepoint`s back into a byte string.
- `Utf8String::get_chars` exposes the decoded vector by value.
- `Utf8String::nfc_normalize` is the object-oriented normalization entry point.
- Free functions `is_alphabetic`, `is_ascii_only`, `is_numeric`, `is_nfc_qc_no`, `is_nfc_qc_maybe`, and `nfc_quick_check` define the procedural API.
- `enum class QuickCheckResult { YES, NO, MAYBE }` standardizes quick-check outcomes.

## Control flow
- Most control flow is inline in `make_utf8_string`: construct a `BufferInputSource`, ask it for decoded characters, and return either a constructed `Utf8String` or `tl::nullopt`.
- `as_string` iterates the internal `Codepoint` vector and concatenates each code point's string form.
- The rest of the behavior is delegated to out-of-line implementations in `rust-unicode.cc`.

## Dependencies
- Includes `optional.h`, `rust-system.h`, and `rust-input-source.h`.
- Depends on `Codepoint`, `BufferInputSource`, `tl::optional`, and standard library containers/streams provided by those headers.
- The selftest declarations under `CHECKING_P` depend on `selftest` infrastructure but do not include it directly here.

## Integration points
- Consumer code can parse arbitrary UTF-8 into `Utf8String`, inspect code points, normalize them to NFC, or query Unicode properties.
- `rust-unicode.cc` is the sole implementation companion for the declared functions and tests.
- The `selftest` declarations make the implementation's checking hooks available to the wider GCC selftest registration machinery.

## Risks
- `Utf8String` copies vectors in its constructor and getter, so repeated use may create avoidable allocations.
- The header exposes `get_chars()` by value rather than by reference or view, which simplifies ownership but increases copy cost.
- The API surface assumes `BufferInputSource` is the canonical UTF-8 validator; any mismatch between parser semantics and later normalization expectations would surface here first.

## Test/build signals
- Build success requires matching definitions for all declared free functions and `Utf8String::nfc_normalize`.
- Under `CHECKING_P`, the declarations advertise three selftests: `rust_nfc_qc_test`, `rust_utf8_normalize_test`, and `rust_utf8_property_test`, which are implemented in `rust-unicode.cc`.
