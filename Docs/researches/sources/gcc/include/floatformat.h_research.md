# Research: sources/gcc/include/floatformat.h

## Purpose
This header describes floating-point bit layouts so tools can decode and encode target floating formats independently of the host machine's native representation. It is explicitly shared with GDB-style debugging use cases.

## Important APIs/data structures
The core type is `struct floatformat`, which records byte order, total bit size, sign/exponent/mantissa field locations, exponent bias and NaN encoding, whether the integer bit is explicit, a debug name, a validator callback, and an optional `split_half` descriptor for composite formats like IBM long double. Supporting enums are `floatformat_byteorders` and `floatformat_intbit`. The header declares many canonical descriptors such as `floatformat_ieee_single_big`, `floatformat_ieee_double_little`, `floatformat_i387_ext`, `floatformat_ibm_long_double_big`, and `floatformat_bfloat16_little`, plus conversion helpers `floatformat_to_double`, `floatformat_from_double`, and `floatformat_is_valid`.

## Control flow
At runtime, clients choose a format descriptor and pass raw bytes plus that descriptor into the conversion or validation helpers. The descriptor drives all interpretation: byte concatenation order, extraction of sign/exponent/mantissa fields, optional split-half decoding, and format-specific validation through the embedded callback.

## Dependencies
The header includes `ansidecl.h` and depends on implementations of the declared format descriptors and conversion routines. It assumes raw storage is accessible as byte arrays or opaque `void *` blobs.

## Integration points
This is a cross-target bridge between binary debug data and host-side consumers. Debuggers, object readers, and compilers that need to inspect target constants or registers can all share the same format table definitions rather than duplicating per-architecture floating rules.

## Risks
All interpretation hinges on the accuracy of each descriptor. A wrong bit position or bias silently corrupts values. Conversion is lossy for formats wider or stranger than host `double`, because the public API normalizes through `double`. The `split_half` mechanism also means some formats are not single contiguous IEEE encodings, so simplistic consumers that inspect only top-level fields could mis-handle composite types.

## Test/build signals
The header exposes a large matrix of named format descriptors, which is a clear compatibility surface. Good tests should round-trip representative values across big/little/split formats, verify NaN and special-value handling, and exercise `floatformat_is_valid` on malformed encodings. Build checks should ensure all declared global descriptors are defined.
