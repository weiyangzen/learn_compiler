# Research: sources/gcc/include/md5.h

## Purpose
This header declares the libiberty MD5 hashing interface and the state structure used by incremental digest computation. It also contains portability logic for selecting a 32-bit unsigned type and a pointer-sized integer type without requiring configure-time execution of test binaries.

## Important APIs/data structures
- `struct md5_ctx`: the incremental hash state with words `A`, `B`, `C`, `D`, a two-word byte counter `total`, buffered byte count `buflen`, and an aligned `buffer[128]`.
- Initialization and incremental update APIs:
  - `md5_init_ctx`
  - `md5_process_block`
  - `md5_process_bytes`
- Finalization and state readout APIs:
  - `md5_finish_ctx`
  - `md5_read_ctx`
- One-shot convenience APIs:
  - `md5_stream`
  - `md5_buffer`
- Portability typedefs:
  - `md5_uint32`
  - `md5_uintptr`
- `USE_SYSTEM_MD5` switches the header from the bundled API to `#include_next <md5.h>`.

## Control flow
The intended call sequence is explicit in the declarations and comments. Callers either use the one-shot helpers `md5_stream` and `md5_buffer`, or they allocate a `struct md5_ctx`, initialize it with `md5_init_ctx`, feed aligned or arbitrary chunks through `md5_process_block` or `md5_process_bytes`, and finalize with `md5_finish_ctx`. `md5_read_ctx` provides a snapshot of the current state without finishing the computation. The header itself contains only type-selection control flow through preprocessor branches that choose integer typedefs based on available headers and width macros.

## Dependencies
- `<stdio.h>` for `FILE`.
- Optional `<limits.h>`, `<stdint.h>`, and `<sys/types.h>` depending on feature macros and `_LIBC`.
- `ansidecl.h` for attributes such as `ATTRIBUTE_ALIGNED_ALIGNOF`.
- Build-time feature macros including `USE_SYSTEM_MD5`, `_LIBC`, `HAVE_SYS_TYPES_H`, and `HAVE_STDINT_H`.

## Integration points
This file integrates with both libiberty consumers and environments that prefer a system-supplied MD5 implementation. The incremental API is suitable for compilers, linkers, or archive tools that hash streams in chunks, while the one-shot helpers fit simpler call sites. The aligned output-buffer warning also signals integration with low-level code that may place digests into packed structures or custom buffers.

## Risks
- The header will intentionally trigger a compile failure if it cannot infer a 32-bit unsigned type, which is correct but brittle on unusual targets.
- Comments require `md5_process_block` lengths to be multiples of 64 bytes; misuse is a caller bug with no type-level enforcement.
- The result buffers for `md5_finish_ctx` and `md5_read_ctx` may need 32-bit alignment on some systems, so careless callers can create undefined behavior.
- MD5 is cryptographically obsolete for security-sensitive use, though the header itself does not discuss threat models and may still be appropriate for non-adversarial checksums.

## Test/build signals
The extensive typedef-selection preprocessor logic is itself a build signal: host configuration problems will fail fast during compilation. `USE_SYSTEM_MD5` provides another integration signal by allowing builds to route to a system header instead of the bundled declarations. There are no inline tests here, so runtime confidence depends on downstream digest tests and known-answer vectors exercised elsewhere.
