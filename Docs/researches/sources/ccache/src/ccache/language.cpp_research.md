# Research: sources/ccache/src/ccache/language.cpp
## Purpose
Maps filenames and compiler-language identifiers to ccache’s supported language model and preprocessed-language equivalents.

## Important APIs/Data Structures
- `language_for_file`, `p_language_for_language`, `extension_for_language`, `language_is_supported`, and `language_is_preprocessed`.
- Static tables `k_ext_lang_table` and `k_lang_p_lang_table` define supported suffix/language and language/preprocessed-language mappings.

## Control Flow
- `language_for_file` special-cases Clang `.cu` as `"cuda"` and otherwise linearly scans the extension table.
- Other helpers linearly scan mapping tables and return empty strings for unsupported inputs.

## Dependencies
- Depends on `CompilerType` from `config.hpp` and filesystem path helpers.

## Integration Points
- Used during argument analysis and source classification so ccache can decide whether an invocation is cacheable and what preprocessing mode applies.

## Risks
- Supported-language policy is table-driven; missing a new extension or language alias will make an otherwise cacheable compile look unsupported.
- Case-sensitive extension handling is explicit, so new extensions must account for both uppercase and lowercase conventions where needed.

## Test/Build Signals
- The compact table-driven design is well-suited for exhaustive mapping tests, especially around CUDA/Clang and preprocessed-language identities.
