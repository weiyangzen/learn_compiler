# Research: sources/cmake/Utilities/cmcurl/lib/curlx/basename.h

## Purpose
- Declares or aliases the internal basename helper depending on platform support.

## Important APIs/Data Structures
- Declares `curlx_basename(char *path)` when no system `basename` exists.
- Otherwise includes `<libgen.h>` when available and aliases `curlx_basename(x)` to `basename(x)`.

## Control Flow
- Entire behavior is compile-time selection based on `HAVE_BASENAME` and `HAVE_LIBGEN_H`.
- No runtime logic exists in the header.

## Dependencies
- Includes `curl_setup.h` and conditionally `<libgen.h>`.

## Integration Points
- Lets callers use `curlx_basename` uniformly while the build chooses native or fallback behavior.

## Risks
- Semantics can differ between the system `basename()` and the local fallback implementation, so caller expectations may vary by platform.

## Test/Build Signals
- Cross-platform compilation is the main signal here.
- No direct tests are referenced.

