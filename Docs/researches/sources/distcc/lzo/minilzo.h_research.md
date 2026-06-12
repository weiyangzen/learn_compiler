# Research: sources/distcc/lzo/minilzo.h

## Purpose
`minilzo.h` is the public interface for the bundled miniLZO subset. It exposes the minimal constants and function declarations needed to initialize the library, allocate compression work memory, and invoke LZO1X compression or decompression from distcc or its tests.

## Important APIs/Data Structures
- `MINILZO_VERSION` encodes the miniLZO release (`0x20a0`, corresponding to 2.10).
- `LZO1X_1_MEM_COMPRESS` and alias `LZO1X_MEM_COMPRESS` define the required size of the caller-provided compression work memory.
- `LZO1X_MEM_DECOMPRESS` is `0`, documenting that decompression requires no separate work buffer.
- Exported function declarations:
  - `lzo1x_1_compress(...)`
  - `lzo1x_decompress(...)`
  - `lzo1x_decompress_safe(...)`
- Through included LZO headers, users also receive core types such as `lzo_bytep`, `lzo_uint`, `lzo_uintp`, and `lzo_voidp`, plus the `lzo_init()` macro.

## Control Flow
- Inclusion begins with a hard guard against mixing the full LZO headers and miniLZO (`__LZOCONF_H_INCLUDED` check).
- If `MINILZO_HAVE_CONFIG_H` is defined, the header imports project-local autoconf settings before loading core LZO definitions.
- It includes `lzodefs.h` first, then `lzoconf.h`, and verifies that the embedded LZO version exposed there matches `MINILZO_VERSION`.
- The header then publishes the compression/decompression API inside an `extern "C"` block for C++ consumers.

## Dependencies
- Standard headers: `<limits.h>` and `<stddef.h>`.
- Local headers: `lzodefs.h` and `lzoconf.h`.
- Optional generated header: `config.h` when `MINILZO_HAVE_CONFIG_H` is enabled.

## Integration Points
- `sources/distcc/lzo/minilzo.c` is the implementation partner for all declarations in this header.
- `sources/distcc/lzo/testmini.c` includes this header directly and uses the work-memory macros plus the compression/decompression prototypes.
- Any distcc code that vendors miniLZO should include this header instead of reaching into the larger upstream LZO header set.

## Risks
- The header intentionally forbids simultaneous use with the full LZO headers; mixed inclusion orders in consumers will hard-fail compilation.
- Work-memory sizing is part of the API contract. Callers that under-allocate `wrkmem` will trigger undefined behavior in compression.
- Version lockstep is strict. Updating one of `minilzo.h`, `lzoconf.h`, or `minilzo.c` without the others will break builds via the mismatch guard.

## Test/Build Signals
- Successful compilation of `testmini.c` confirms the declarations, types, and version checks line up with the implementation and supporting headers.
- The `MINILZO_VERSION` versus `LZO_VERSION` check provides an immediate build-time signal if vendored header files drift out of sync.
