# Research: sources/cmake/Utilities/cmcurl/lib/amigaos.h

## Purpose
This header exposes the Amiga initialization hooks while collapsing them to no-ops on non-Amiga or unsupported build configurations.

## Important APIs/Data Structures
- `Curl_amiga_init(void)` returns a `CURLcode` startup status.
- `Curl_amiga_cleanup(void)` releases platform resources.
- No structs are defined here; the header is purely a portability shim.

## Control Flow
The header uses a narrow compile guard: only builds targeting Amiga with BSD socket prototypes and either non-AmiSSL or AmigaOS4 get the real declarations. All other builds receive macro replacements, with `Curl_amiga_init()` evaluating to `CURLE_OK` and `Curl_amiga_cleanup()` to `Curl_nop_stmt`.

## Dependencies
- Includes `curl_setup.h`.
- Relies on `Curl_nop_stmt` and `CURLcode` being available through curl core headers.

## Integration Points
- Lets generic startup code call Amiga hooks unconditionally without surrounding platform ifdefs.
- Keeps platform branching centralized in one header rather than spread through callers.

## Risks
- The declaration guard mirrors the implementation guard closely; if one changes without the other, link or behavior mismatches will appear.
- Macro substitution means callers cannot take the function address in disabled configurations.

## Test/Build Signals
- The no-op macro path is a signal that this platform support is optional and intended to disappear cleanly from most builds.
- The tight feature condition reflects that AmiSSL and AmigaOS4 networking require different handling from the rest of the tree.
