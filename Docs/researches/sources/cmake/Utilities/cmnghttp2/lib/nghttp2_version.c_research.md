# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_version.c

## Purpose
`nghttp2_version.c` provides the vendored nghttp2 version query function. It exposes a static `nghttp2_info` record and returns it when the caller's minimum required version is satisfied.

## Important APIs/Data Structures
- Static `nghttp2_info version` initialized from build macros:
  - `NGHTTP2_VERSION_AGE`
  - `NGHTTP2_VERSION_NUM`
  - `NGHTTP2_VERSION`
  - `NGHTTP2_PROTO_VERSION_ID`
- `nghttp2_info *nghttp2_version(int least_version)`: returns `NULL` if the requested version number exceeds the compiled library version, else returns the static record.

## Control Flow
The logic is a single comparison: reject if `least_version > NGHTTP2_VERSION_NUM`, otherwise return the address of the static version object.

## Dependencies
- `<nghttp2/nghttp2.h>` and optional configuration macros from `config.h`.

## Integration Points
- This is the standard library-version query hook for consumers that want runtime compatibility checks against the vendored nghttp2 copy.

## Risks
- The returned pointer is to static storage; callers must not attempt to free or mutate it.
- Compatibility is based only on numeric comparison against `NGHTTP2_VERSION_NUM`, so more nuanced ABI concerns are outside this function.

## Test/Build Signals
- Build correctness is tied to the nghttp2 version macros being populated consistently.
- Runtime testing is straightforward: exact-version, older-version, and newer-version requests should cover behavior.
