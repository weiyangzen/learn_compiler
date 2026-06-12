# Research: sources/cmake/Utilities/cmcurl/lib/curl_fnmatch.c
## Purpose
Implements curl's filename-pattern matcher for FTP when the platform lacks `fnmatch()`. It supports a limited glob syntax tailored to protocol use rather than full Unicode-aware shell matching.

## Important APIs/Data Structures
The exported API is `Curl_fnmatch()`. Important internal pieces are `parsekeyword()`, `setcharset()`, `setcharorrange()`, `charclass()`, and the recursive `loop()` matcher. The charset parser uses compact sentinel slots such as `CURLFNM_NEGATE`, `CURLFNM_ALNUM`, and related keyword markers inside a 256-byte character map.

## Control Flow
If `HAVE_FNMATCH` is defined, the file simply delegates to libc `fnmatch()` and translates its return codes. Otherwise, `Curl_fnmatch()` calls `loop()`, which walks the pattern and string together, recursing on `*` with a bounded `maxstars` backtracking depth, consuming `?`, escapes, and bracket expressions through `setcharset()`.

## Dependencies
The file includes `curl_fnmatch.h` and indirectly relies on curl's ASCII classification macros like `ISLOWER`, `ISDIGIT`, and `ISPRINT`. In the system-backed path it also depends on `<fnmatch.h>`.

## Integration Points
The matcher is only compiled when FTP support is present. Higher-level FTP wildcard expansion can call this function without caring whether matching came from curl's fallback or the system library.

## Risks
The fallback explicitly lacks UTF/Unicode support and intentionally limits recursion by `maxstars`, which can reject patterns that a fuller implementation would match. Charset parsing is also subtle, especially around negation, ranges, and malformed bracket syntax, so parser drift could change matching behavior.

## Test/Build Signals
The file references `@unittest: 1307`, which is the clearest direct test signal in this subset. Build behavior changes with `CURL_DISABLE_FTP` and `HAVE_FNMATCH`, so both fallback and system-backed paths deserve coverage.
