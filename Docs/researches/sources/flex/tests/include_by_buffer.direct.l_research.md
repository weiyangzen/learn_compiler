# Research: sources/flex/tests/include_by_buffer.direct.l

## Purpose
This scanner tests recursive file inclusion by manually managing a stack of flex buffer objects. It models a preprocessor-like `#include <file>` feature using classic non-reentrant buffer switching APIs.

## Important APIs / Data Structures
Key pieces are start condition `GET_FILENAME`, `yybuffer include_stack[MAX_INCLUDE_DEPTH]`, `include_stack_ptr`, `yy_current_buffer()`, `yy_create_buffer`, `yy_switch_to_buffer`, `yy_delete_buffer`, and `yyecho()`. The global `error` flag records fatal input or file-open failures.

## Control Flow
In `INITIAL`, normal text is echoed verbatim, while a line beginning with `#include <` enters `GET_FILENAME`. There the filename token is stripped of the trailing `>`, the current buffer is pushed onto `include_stack`, the named file is opened, and scanning switches to a new buffer for that file. On EOF, the scanner either terminates if the stack is empty or closes the current file, deletes the current buffer, and resumes the previous buffer.

## Dependencies
The file depends on stdio/stdlib, `config.h`, and traditional non-reentrant flex buffer APIs. It expects include filenames to be accessible relative to the process working directory.

## Integration Points
It integrates with the fixture chain `include_by_buffer.direct.txt`, `_2.txt`, and `_3.txt`, which exercise nested inclusion. The `main` function provides the executable wrapper and final success/failure reporting.

## Risks
`MAX_INCLUDE_DEPTH` is fixed at 10, so deeper recursion would overflow the manual stack. Error handling terminates scanning immediately, and there is no recovery for malformed include syntax.

## Test / Build Signals
Successful behavior is echoed text from the root and included files in correct nesting order followed by `TEST RETURNING OK.`. Failures include inability to open include files or invalid include syntax.
