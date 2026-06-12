# Research: sources/distcc/lzo/minilzo.c

## Purpose
`minilzo.c` is the single-file implementation of the embedded miniLZO subset bundled with distcc. It packages platform configuration checks, compatibility shims, utility routines, and the concrete LZO1X compression and decompression algorithms so distcc can build against a self-contained compressor without requiring a system LZO installation.

## Important APIs/Data Structures
- Exported version and metadata APIs include `lzo_copyright()`, `lzo_version()`, `lzo_version_string()`, and `lzo_version_date()`.
- Initialization and validation are handled by `_lzo_config_check()` and `__lzo_init_v2(...)`; callers normally reach these through the `lzo_init()` macro declared in LZO headers.
- Compression entry point: `lzo1x_1_compress(const lzo_bytep src, lzo_uint src_len, lzo_bytep dst, lzo_uintp dst_len, lzo_voidp wrkmem)`.
- Decompression entry points: `lzo1x_decompress(...)` and `lzo1x_decompress_safe(...)`.
- Internal dictionary state for compression is stored in `wrkmem`, cast to `lzo_dict_p`, and indexed through macros such as `DINDEX`, `GINDEX`, and `UPDATE_I`.
- `union lzo_config_check_union` is used to probe endianness, alignment, and unaligned-access helper correctness during runtime configuration checks.

## Control Flow
- The file starts with a large portability layer that normalizes compiler, ABI, and libc behavior before algorithm code is compiled. That setup decides which headers, intrinsics, pointer rules, and optimized copy paths are available.
- `_lzo_config_check()` constructs controlled byte patterns inside `union lzo_config_check_union` and verifies that endian-sensitive macros like `UA_GET_LE16`, `UA_GET_NE32`, and optional bit-operation helpers return the expected values. `__lzo_init_v2(...)` validates caller-supplied type sizes against compiled sizes and then delegates to `_lzo_config_check()`.
- `lzo1x_1_compress()` processes the input in chunks, optionally clears the work dictionary in deterministic mode, and delegates block matching to `do_compress(...)`. `do_compress(...)` scans for repeated substrings, emits literal runs for unmatched spans, and encodes back-references using M2/M3/M4 marker formats depending on match length and offset. After block processing, the wrapper emits any trailing literals and appends the LZO end marker.
- `lzo1x_decompress()` and `lzo1x_decompress_safe()` share the same macro-generated decoder skeleton. The decoder alternates between literal-run expansion and match-copy expansion, tracking input (`ip`) and output (`op`) pointers until the explicit end-of-stream marker is found. The “safe” variant enables stricter `NEED_IP`, `NEED_OP`, and look-behind checks so malformed streams return specific overrun error codes rather than relying on caller discipline.

## Dependencies
- Includes standard headers such as `<limits.h>`, `<stddef.h>`, and in some configurations `<string.h>` plus compiler-specific intrinsics.
- Pulls in `minilzo.h`, and from there the LZO configuration/type definitions in `lzodefs.h` and `lzoconf.h`.
- Uses a dense network of LZO macros for pointer math, endian-aware loads/stores, branch prediction, and platform feature detection.

## Integration Points
- `sources/distcc/lzo/testmini.c` exercises `lzo_init()`, `lzo1x_1_compress()`, `lzo1x_decompress()`, and version helpers against this implementation.
- Distcc can vendor this source directly into its build instead of linking to an external `liblzo`, which matters for portable or bootstrapping-oriented builds.
- The public ABI exported here must remain synchronized with declarations in `sources/distcc/lzo/minilzo.h`; the header enforces this with a version mismatch check.

## Risks
- This is heavily macro-specialized C with architecture-dependent fast paths; small edits can silently change alignment, bounds, or deterministic-compression behavior across platforms.
- The plain `lzo1x_decompress()` entry point trusts the caller more than the safe variant, so downstream code must choose the safe API when handling untrusted compressed data.
- Runtime initialization can fail if compiler assumptions, integer widths, or unaligned-access helpers do not match expectations, which is a signal of toolchain or porting issues rather than ordinary runtime failure.
- The file bundles upstream third-party code; local modifications increase the cost of future rebases against upstream miniLZO releases.

## Test/Build Signals
- `testmini.c` is the nearest in-tree smoke test for the compiled API surface and round-trip behavior.
- Successful compilation across compilers is itself a signal because the file contains extensive compile-time feature detection and compatibility branches.
- A failing `lzo_init()`/`__lzo_init_v2()` path indicates platform-configuration breakage before compression is attempted.
