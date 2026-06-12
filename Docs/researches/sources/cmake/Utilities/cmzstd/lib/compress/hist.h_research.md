# Research: sources/cmake/Utilities/cmzstd/lib/compress/hist.h

## Purpose
This header defines the byte-histogram API used by zstd’s entropy coders. It exposes both safe and unsafe counting entry points, plus the fixed workspace contract required by the faster implementations in `hist.c`.

## Important APIs/Data Structures
- Public functions:
  - `size_t HIST_count(...)`
  - `unsigned HIST_isError(size_t code)`
  - `size_t HIST_count_wksp(...)`
  - `size_t HIST_countFast(...)`
  - `size_t HIST_countFast_wksp(...)`
  - `unsigned HIST_count_simple(...)`
  - `void HIST_add(...)`
- Workspace constants:
  - `HIST_WKSP_SIZE_U32 1024`
  - `HIST_WKSP_SIZE (HIST_WKSP_SIZE_U32 * sizeof(unsigned))`

The interface is byte-oriented: comments assume the effective alphabet is bounded by `*maxSymbolValuePtr`, and the implementation uses a 1 KB scratch layout.

## Control Flow
There is no executable logic in the header, but the comments document the intended decision tree:
- `HIST_count()` is the checked, general API.
- `HIST_count_wksp()` is the same API with caller-managed scratch memory to reduce stack usage.
- `HIST_countFast()` and `HIST_countFast_wksp()` trade safety for speed by trusting input symbols.
- `HIST_count_simple()` is slower for large inputs but requires no extra workspace.
- `HIST_add()` is the lowest-level accumulator that does not reset the table.

## Dependencies
- `../common/zstd_deps.h` for `size_t` and platform abstraction.
- The implementation in `hist.c` additionally relies on `mem.h`, `debug.h`, and `error_private.h`, but those are not exposed here.

## Integration Points
- `fse_compress.c` includes this header directly and uses the workspace-aware counting APIs.
- `huf_compress.c` includes it for histogram collection and compressibility heuristics.
- The workspace constants are part of the contract for any caller that wants to avoid internal stack allocation.

## Risks
- The unsafe APIs are clearly documented as potentially segfaulting if the caller supplies an insufficient symbol bound.
- The header comments describe alignment and workspace-size preconditions, so callers that ignore them will fail in implementation-specific ways.
- Since the interface returns `size_t` that may be either a frequency or an encoded error, callers must consistently use `HIST_isError()`.

## Test/Build Signals
- Build success depends on the declaration signatures matching `hist.c`.
- Any unit exercising entropy table builders indirectly validates the workspace constants and count semantics here.
- Good API-level tests would distinguish safe versus unsafe calls and verify that `HIST_count_wksp()` and `HIST_count()` produce the same histogram on valid input.
