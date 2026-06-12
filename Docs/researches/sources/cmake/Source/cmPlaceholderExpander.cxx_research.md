# Research: sources/cmake/Source/cmPlaceholderExpander.cxx

- Purpose: Implements the common placeholder scanning and replacement loop for `cmPlaceholderExpander`.
- Important APIs/data structures: `ExpandVariables` walks the input string, tracks `start`, `end`, `pos`, and an `expandedInput` buffer, and uses `cmsysString_isalpha` to validate placeholder starts.
- Control flow: The function finds `<`, skips malformed placeholders whose first payload character is not alphabetic, extracts the substring between `<` and `>`, calls `ExpandVariable`, collapses double spaces when an expansion disappears, appends the trailing remainder, and trims one trailing space from the final result.
- Dependencies: Uses `cmsys/String.h` character helpers.
- Integration points: Any subclass inherits identical parsing behavior and only customizes value lookup.
- Risks: Placeholder syntax is intentionally simplistic and stops on the next `>`; non-alpha placeholder starts are skipped rather than treated as errors, and unconditional trailing-space trimming can subtly change strings unrelated to variable replacement.
- Test/build signals: Relevant tests are malformed placeholders, adjacent placeholders, empty replacements between spaces, and preservation of ordinary `<` text that is not a valid variable token.
