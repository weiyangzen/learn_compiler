# Research: sources/distcc/lzo/lzoconf.h

## Purpose
Provides the public configuration layer for the bundled LZO compression library used by distcc. It defines version metadata, core integral and pointer types, function-call conventions, callback structures, and public API prototypes that higher-level compression code depends on.

## Important APIs/Data Structures
- Version macros: `LZO_VERSION`, `LZO_VERSION_STRING`, and `LZO_VERSION_DATE`.
- Core types: `lzo_uint`, `lzo_int`, `lzo_xint`, pointer typedef macros such as `lzo_bytep`, and boolean type `lzo_bool`.
- Function pointer types: `lzo_compress_t`, `lzo_decompress_t`, `lzo_optimize_t`, `lzo_alloc_func_t`, `lzo_free_func_t`, and `lzo_progress_func_t`.
- Callback struct: `struct lzo_callback_t` carrying allocator hooks, progress hooks, and user data.
- Initialization and public entrypoints: `lzo_init()`, `__lzo_init_v2`, version queries, memory helpers, and checksum/compression-related declarations.

## Control Flow
At compile time the header validates host limits, includes `lzodefs.h`, selects ABI-appropriate integer types, and runs many compile-time assertions to guarantee size compatibility. At use time, consumers are expected to call `lzo_init()` first so the runtime can confirm that the library and compiler agree on layout assumptions before compression functions are used.

## Dependencies
Depends on `<limits.h>`, `<stddef.h>`, and the architecture/compiler detection machinery in `lzo/lzodefs.h`.
- Optionally depends on `config.h` when `LZO_HAVE_CONFIG_H` is defined.

## Integration Points
This header is the main contract between distcc’s compression code and the embedded LZO library.
- Distcc prototypes such as `dcc_r_bulk_lzo1x` and `dcc_compress_file_lzo1x` in `distcc.h` conceptually build on the types and initialization rules defined here.

## Risks
The header encodes many platform assumptions, and failures are intentionally surfaced as compile-time errors. That is good for safety but increases portability sensitivity.
- Type-size mismatches, nonstandard compilers, or unsupported memory models can break builds before any C file is compiled.
- Because the file mixes public API declarations with deep portability logic, local modifications are high risk.

## Test/Build Signals
Very strong build signal: successful inclusion means the toolchain, ABI detection, and compile-time assertions all agree.
- The public prototypes and `lzo_init()` contract indicate this header is central to any distcc path that enables LZO compression.
