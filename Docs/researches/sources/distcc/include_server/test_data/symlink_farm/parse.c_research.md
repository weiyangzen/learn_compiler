# Research: sources/distcc/include_server/test_data/symlink_farm/parse.c

## Purpose
Mirrors the parser stress fixture `parse.c` inside a symlink farm. It verifies that tokenization of odd include spellings still works when the translation unit is reached through symbolic links.

## Important APIs/Data Structures
- Uses malformed-looking `#includenext "incnext.h"` to test directive recognition.
- Exercises angle includes, quote includes, line continuation in directives, embedded comments, and a trailing comment on an include line.
- Includes `"foo.h"` to force traversal into the linked `dfoo` subtree.

## Control Flow
There is no runtime flow. Preprocessing walks a sequence of include directives with varying syntax forms, including a continued directive that resolves `"quote1.c"` and a final quoted include into `foo.h`.

## Dependencies
Depends on linked directories `dfoo` and `dbar`, as well as any harness-provided `angle.c`, `quote.c`, `quote1.c`, and `incnext.h` files.
- The file itself is a symlink to `../parse.c`.

## Integration Points
Integrates lexical parsing, include classification, and symlink-aware path traversal in one compact fixture.
- Serves as the symlink-topology counterpart to `test_data/parse.c`.

## Risks
The intentionally irregular syntax can expose parser assumptions about whitespace, comments, or the exact spelling of `include_next`.
- Symlink farms can reveal cache-key bugs where equivalent files are analyzed twice or associated with the wrong include directory stack.

## Test/Build Signals
Strong regression-test signal due to dense coverage of include spellings.
- Being a linked copy indicates the same syntax should succeed under both direct and symlinked source layouts.
