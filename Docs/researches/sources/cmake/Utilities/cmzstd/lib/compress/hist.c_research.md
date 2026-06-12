# Research: sources/cmake/Utilities/cmzstd/lib/compress/hist.c

## Purpose
This file implements byte histogram construction for entropy coders. In this subset it serves as the counting backend used by both FSE and Huffman compression to estimate symbol frequencies, detect RLE or incompressible inputs, and build normalization tables.

## Important APIs/Data Structures
- `unsigned HIST_isError(size_t code)`: forwards to the shared error system.
- `void HIST_add(unsigned* count, const void* src, size_t srcSize)`: increments an existing 256-entry style count table.
- `unsigned HIST_count_simple(...)`: stack-free scalar counting with bounds assertions.
- `size_t HIST_countFast_wksp(...)`: fast histogram using caller-provided aligned workspace and trusting the max symbol bound.
- `size_t HIST_count_wksp(...)`: checked histogram using caller-provided aligned workspace.
- Optional wrappers when unused functions are allowed:
  - `HIST_countFast(...)`
  - `HIST_count(...)`
- Internal pieces:
  - `HIST_checkInput_e`: selects trusted vs validated input handling.
  - `HIST_count_parallel_wksp(...)`: four-lane counting engine using 4 x 256 temporary counters in workspace.

## Control Flow
- `HIST_add()` is the minimal loop: iterate over bytes and increment `count[*ip]`.
- `HIST_count_simple()` zeros the caller count table, handles the empty-input fast path, counts bytes one by one with an assertion that symbols stay within the declared alphabet, then scans back from `maxSymbolValue` to tighten the effective range and scans forward to compute `largestCount`.
- `HIST_count_parallel_wksp()` is the main optimized path for larger inputs:
  - validates assumptions such as `*maxSymbolValuePtr <= 255`
  - zeroes four 256-entry counter tables in caller workspace
  - processes the input in 16-byte stripes using `MEM_read32()` and four independent counter banks to improve out-of-order execution
  - folds the four banks back into one table, computes the maximum count, then shrinks the effective maximum symbol value
  - optionally errors if the real maximum symbol exceeds the caller-declared bound
- `HIST_countFast_wksp()` chooses `HIST_count_simple()` for small inputs under a heuristic threshold of 1500 bytes, otherwise uses the parallel worker if alignment and workspace checks pass.
- `HIST_count_wksp()` enforces workspace constraints, then either uses the validated parallel path or delegates to the fast variant when the caller accepts the full byte alphabet.

## Dependencies
- `../common/mem.h`: byte and integer typedefs plus `MEM_read32()`.
- `../common/debug.h`: assertions and debug logging.
- `../common/error_private.h`: shared `ERROR(...)` encoding.
- `hist.h`: public declarations and workspace-size constants.
- `zstd_deps.h` enters transitively through `hist.h` for `ZSTD_memset` and `ZSTD_memmove`.

## Integration Points
- `fse_compress.c` includes `hist.h` and uses `HIST_count_wksp()` when building FSE normalization and weight tables.
- `huf_compress.c` uses both `HIST_count_simple()` and `HIST_count_wksp()` to decide whether Huffman compression is worthwhile and to build code tables.
- The error results from this file are expected to be interpreted through the same error conventions used in `zstd_common.c`.

## Risks
- The fast and simple variants are explicitly unsafe when callers understate the allowed symbol range; the comments note they may segfault rather than return an error.
- Workspace alignment is a hard precondition. Misaligned buffers return `ERROR(GENERIC)`.
- The optimized path assumes 8-bit symbols and fixed 256-entry intermediate tables, so it is not a general histogram implementation.
- Heuristic thresholds such as `sourceSize < 1500` or incompressibility decisions in callers are policy choices, not correctness guarantees.

## Test/Build Signals
- Successful compilation proves the workspace constants and `unsigned`-sized buffers match the implementation.
- Debug builds can catch out-of-range symbols via `assert(*ip <= maxSymbolValue)` in `HIST_count_simple()`.
- Runtime tests should cover empty input, single-symbol input, inputs near the 1500-byte heuristic boundary, insufficient workspace, and cases where the real max symbol exceeds the caller-provided limit.
