# Research: sources/cmake/Utilities/cmexpat/lib/ascii.h

## Purpose
This header gives Expat named constants for ASCII letters, digits, and punctuation used throughout tokenization code. It avoids scattering raw numeric literals across parser logic and keeps character classification code explicit and portable.

## Important APIs/data structures
- Macro constants for:
  - uppercase letters `ASCII_A` through `ASCII_Z`
  - lowercase letters `ASCII_a` through `ASCII_z`
  - digits `ASCII_0` through `ASCII_9`
  - structural punctuation such as `ASCII_LT`, `ASCII_GT`, `ASCII_AMP`, `ASCII_QUOT`, `ASCII_APOS`, `ASCII_SPACE`, `ASCII_TAB`, `ASCII_COLON`, `ASCII_SLASH`, and others.
- There are no functions or structs; this file is a compile-time symbol table.

## Control flow
There is no runtime control flow. Including code expands symbolic names into byte values. The practical flow is:
- tokenizer or parser code includes `ascii.h`
- code compares input bytes against named ASCII tokens rather than numeric literals
- the preprocessor resolves all names at compile time.

## Dependencies
- No local includes and no type requirements.
- Depends only on the C preprocessor.

## Integration points
- Used by Expat internals that implement XML token recognition and entity/markup parsing.
- Complements table-driven headers such as `asciitab.h`, `iasciitab.h`, and `utf8tab.h`: those encode classifications, while `ascii.h` provides readable literal names for specific byte comparisons.

## Risks
- As macro definitions, these names are globally visible after inclusion and can collide with other code if namespace discipline is poor.
- The file assumes ASCII-compatible encodings for markup-significant bytes, which is consistent with XML parser internals but still worth preserving when refactoring.

## Test/build signals
- Build signal: compilation of tokenizer code that references `ASCII_*` constants.
- Functional signal: correct recognition of XML markup bytes such as `<`, `>`, `/`, `?`, `:` and whitespace indirectly validates these definitions.
- Maintenance signal: because the file is simple and static, regressions would usually come from accidental edits rather than logic bugs.
