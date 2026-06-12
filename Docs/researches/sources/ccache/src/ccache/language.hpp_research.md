# Research: sources/ccache/src/ccache/language.hpp
## Purpose
Declares source-language classification helpers used to infer and validate compiler input modes.

## Important APIs/Data Structures
- `language_for_file`
- `p_language_for_language`
- `extension_for_language`
- `language_is_supported`
- `language_is_preprocessed`

## Control Flow
- The interface separates filename-based inference from language-string transformations.

## Dependencies
- Depends on `CompilerType` via `config.hpp`, filesystem paths, and standard strings.

## Integration Points
- Used by argument parsing and cacheability checks elsewhere in ccache.

## Risks
- Since return values are plain strings/string_views, callers must treat empty values as unsupported and not as a distinct language.

## Test/Build Signals
- Small stable interface; table coverage lives in the implementation.
