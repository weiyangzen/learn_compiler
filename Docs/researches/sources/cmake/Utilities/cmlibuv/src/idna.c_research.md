# Research: sources/cmake/Utilities/cmlibuv/src/idna.c

## Purpose
This file implements UTF-8/WTF-8 conversion helpers and IDNA 2008 / Punycode domain-name conversion. It is the text-normalization core used when libuv needs to convert Unicode hostnames or bridge between UTF-16 and WTF-8 representations.

## Important APIs/Data Structures
- `uv__utf8_decode1()` and its slow path decode one UTF-8 code point while validating overlong sequences, surrogates, and range limits.
- `uv__idna_toascii()` converts a potentially Unicode domain to ASCII labels, splitting on ASCII dot and common Unicode dot equivalents.
- `uv__idna_toascii_label()` performs per-label Punycode emission, including the `xn--` prefix and bias/delta adaptation.
- `uv_wtf8_length_as_utf16()`, `uv_wtf8_to_utf16()`, `uv_utf16_length_as_wtf8()`, and `uv_utf16_to_wtf8()` convert between WTF-8 and UTF-16, including surrogate-pair handling.
- Internal helpers `uv__wtf8_decode1()` and `uv__get_surrogate_value()` decode WTF-8 bytes and UTF-16 surrogate sequences.

## Control Flow
- Domain conversion begins in `uv__idna_toascii()`, which scans the input by code point, treats `.` and its Unicode variants as label delimiters, and calls `uv__idna_toascii_label()` for each label.
- Label conversion first validates and counts ASCII versus non-ASCII characters. Pure ASCII labels are copied directly; mixed labels emit `xn--`, copy basic code points, then run the Punycode loop that repeatedly selects the next minimum code point, updates `delta`/`bias`, and appends encoded digits.
- UTF-16/WTF-8 conversion helpers separate length computation from buffer filling. They can either size an output buffer, allocate one, or fill a caller buffer and report `UV_ENOBUFS` with the required length.

## Dependencies
- Internal headers: `uv.h`, `uv-common.h`, `idna.h`.
- C library: `assert.h`, `string.h`, `limits.h`.
- Allocation helpers: `uv__malloc()`.

## Integration Points
- DNS and networking code can use `uv__idna_toascii()` before passing hostnames to system resolver APIs.
- Windows-facing code that needs UTF-16 strings can use the WTF-8 conversion helpers to translate libuv’s internal UTF-8-like storage.
- The matching public/internal declarations live in `idna.h`.

## Risks
- Unicode handling is correctness-sensitive; small changes in delimiter recognition, bias calculation, or surrogate handling can create invalid hostnames or buffer accounting bugs.
- The code permits WTF-8 semantics, not just strict UTF-8, which is useful for Windows path/process interop but surprising if a caller expects Unicode normalization.
- Several loops rely on overflow checks around `delta`, `h`, and buffer pointers; regressions here would surface as truncation or incorrect `UV_E2BIG`/`UV_ENOBUFS` handling.

## Test/Build Signals
- The file uses many assertions, suggesting it expects upstream validation and test coverage around edge-case encodings.
- No platform ifdefs are present inside the core algorithm, so behavior should be portable once compiled.
- Build success requires `ssize_t` from `uv.h` and the internal allocation helpers from `uv-common.h`.
