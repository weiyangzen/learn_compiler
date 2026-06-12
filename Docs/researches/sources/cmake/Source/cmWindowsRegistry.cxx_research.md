# Research: sources/cmake/Source/cmWindowsRegistry.cxx

## Purpose
Implements a Windows-registry access layer for CMake that can read typed values, list value names and subkeys, and expand embedded registry expressions while handling 32-bit versus 64-bit registry views.

## Important APIs/Data Structures
- `cmWindowsRegistry::ReadValue`, `GetValueNames`, `GetSubKeys`, and `ExpandExpression` are the public behaviors implemented here.
- `KeyHandler` wraps `HKEY` lifetime, opening keys, converting between UTF-8 and UTF-16, and performing Win32 queries.
- `ExpressionParser` finds `[HKLM/... ]`-style substitutions inside arbitrary strings.
- `ComputeViews` maps logical views such as `Both`, `Host`, and `Target` into concrete `Reg32`/`Reg64` lookup order.

## Control Flow
On Windows, each public query computes an ordered list of registry views and tries them one by one, saving the most recent failure in `LastError` until one succeeds. `KeyHandler` does the real work: it opens the key with the correct WOW64 flags, reads or enumerates values, converts data to narrow strings, expands `REG_EXPAND_SZ`, and flattens `REG_MULTI_SZ`.

`ExpandExpression` repeatedly uses `ExpressionParser` to substitute registry references inside a string. Failed substitutions become `/REGISTRY-NOTFOUND`, while successful substitutions inline the queried value. On non-Windows platforms, registry access returns `nullopt` unless the input string contains no registry syntax, in which case expression expansion is a pass-through.

## Dependencies
- Win32 registry APIs and wide-character conversion functions behind `_WIN32` guards.
- `cmMakefile` for `CMAKE_SIZEOF_VOID_P`, which influences `Target` view selection.
- `cmsys::RegularExpression`, `cmsysString_tolower`, and `cmStringAlgorithms` for parsing and diagnostics.
- `cmValue` for optional makefile definitions.

## Integration Points
This layer supports higher-level CMake features that reference Windows registry data in commands, toolchain discovery, and generator logic. `ExpandExpression` is especially relevant where user-facing properties or command arguments embed registry placeholders.

## Risks
Registry semantics differ by host architecture, target architecture, and WOW64 state, so `ComputeViews` is central and easy to get wrong. Error handling is exception-based internally but optional-return based publicly, which is workable but easy to misread. The expression grammar depends on a single regular expression and may reject unusual but valid registry path spellings.

## Test/Build Signals
Tests should cover view selection on 32-bit and 64-bit hosts, `(default)` handling, `REG_SZ`/`REG_EXPAND_SZ`/`REG_MULTI_SZ`/numeric value conversions, enumeration deduplication across views, and non-Windows fallback behavior. Build success also depends on correct `_WIN32` guarding for non-Windows compilation.
