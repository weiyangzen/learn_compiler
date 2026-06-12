# Research: sources/cmake/Utilities/cmcurl/lib/curlx/dynbuf.c

## Purpose
- Implements a bounded dynamic string/buffer utility used throughout libcurl for request construction, headers, and protocol payload assembly.

## Important APIs/Data Structures
- Operates on `struct dynbuf` from `dynbuf.h`, especially `bufr`, `leng`, `allc`, and `toobig`.
- Public operations include `curlx_dyn_init`, `curlx_dyn_free`, `curlx_dyn_reset`, `curlx_dyn_tail`, `curlx_dyn_addn`, `curlx_dyn_add`, `curlx_dyn_vaddf`, `curlx_dyn_addf`, `curlx_dyn_ptr`, `curlx_dyn_uptr`, `curlx_dyn_len`, `curlx_dyn_take`, and `curlx_dyn_setlen`.
- Internal allocator/growth helper is `dyn_nappend`.

## Control Flow
- `curlx_dyn_init` seeds an empty bounded buffer; subsequent appends funnel through `dyn_nappend`, which computes required capacity, doubles allocations as needed, and NUL-terminates after every update.
- Oversize or allocation failure clears the buffer via `curlx_dyn_free`, making the failure path destructive rather than partial.
- Format-appending goes through either `curlx_dyn_vprintf` in library builds or `curl_mvaprintf` in non-libcurl builds, then appends the generated text.

## Dependencies
- Depends on `curl_setup.h`, `curlx/dynbuf.h`, and `curl_printf.h`.
- Uses allocator macros and, in some build modes, `curl_mvaprintf`/`curl_free`.

## Integration Points
- Acts as the common growable-buffer primitive for higher-level parsing and message-building code across the library.
- The fixed `toobig` limit allows callers to express subsystem-specific safety bounds declared in the header.

## Risks
- Error paths intentionally wipe existing contents, which is safe but can surprise callers expecting partial preservation.
- Correct initialization is mandatory; debug builds use `init == DYNINIT` assertions to catch misuse.
- Capacity growth doubles until fit, so large near-limit inputs can still allocate significantly more than the current payload size.

## Test/Build Signals
- Heavy `DEBUGASSERT` coverage checks initialization and invariants.
- Formatting behavior differs depending on `BUILDING_LIBCURL`, so both library and auxiliary/test-server builds matter.

