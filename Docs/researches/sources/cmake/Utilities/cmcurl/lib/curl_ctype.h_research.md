# Research: sources/cmake/Utilities/cmcurl/lib/curl_ctype.h
## Purpose
Provides curl-local ASCII-oriented character classification macros. It avoids locale-sensitive libc `ctype` behavior and gives parser code predictable results for protocol text.

## Important APIs/Data Structures
The header exports macros such as `ISALPHA`, `ISDIGIT`, `ISXDIGIT`, `ISSPACE`, `ISUNRESERVED`, `ISPRINT`, and `ISNEWLINE`. There are no runtime data structures; the file is pure preprocessor logic.

## Control Flow
There is no function-level control flow. Instead, consuming parsers inline these predicates in tokenization, header parsing, wildcard matching, and encoding parsing code paths.

## Dependencies
This header is intentionally standalone apart from include guards. It relies only on primitive character comparisons and avoids libc classification APIs.

## Integration Points
It is a low-level dependency for many parser-oriented modules, including files in this subset such as `curl_fnmatch.c` and `content_encoding.c`. Its ASCII-only definitions shape what curl treats as blanks, printable bytes, hex digits, and URL-unreserved characters.

## Risks
Because the macros are ASCII-specific, they do not handle locale or Unicode semantics. That is usually intentional for network protocols, but it means any caller expecting multibyte-aware classification will get incorrect results.

## Test/Build Signals
There are no feature guards or runtime hooks. Testing should focus on parser behavior that depends on these macros, especially boundary bytes such as control characters, DEL, and the distinction between `ISSPACE`, `ISBLANK`, and `ISPRINT`.
