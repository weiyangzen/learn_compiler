# Research: sources/flex/tests/alloc_extra.txt

## Purpose
This is a large plain-text fixture used to drive the `alloc_extra_*` scanners through substantial input volume. Its role is to ensure the scanner repeatedly consults `yyextra` while scanning ordinary text, not to validate tokenization semantics.

## Important APIs / Data Structures
There are no code-level APIs in this file. The important structure is the long, multi-paragraph prose body, which forces repeated single-character matches across spaces, punctuation, and newlines.

## Control Flow
The file is consumed sequentially from top to bottom. In the companion scanners every matched character triggers `check_extra(...)`, so each byte effectively becomes a repeated assertion that scanner extra data survived initialization and allocator hooks.

## Dependencies
By itself this file has no dependencies. In practice it depends on being fed to `alloc_extra_c99.l` or `alloc_extra_r.l`, which define the actual scanner behavior.

## Integration Points
The fixture integrates with allocator/extra-data tests by providing enough input to exercise startup allocation, steady-state scanning, and newline handling. Its size also makes it more likely that any early corruption of extra data will be exposed quickly.

## Risks
Because the content is semantically irrelevant, accidental edits can silently weaken coverage if the file becomes too short or too uniform. The reportable behavior is indirect: failures show up in scanner assertions rather than in fixture-local output.

## Test / Build Signals
The expected signal is successful end-to-end scanning with no stderr complaints such as `foo is not 'a'`, `bar is not Hello World`, or `qux is not 'z'`. Build relevance comes from pairing the file with scanners that override allocator entry points and use `extra-type`.
