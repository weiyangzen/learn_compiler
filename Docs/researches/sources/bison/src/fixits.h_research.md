# Research: sources/bison/src/fixits.h

- Purpose: Declares support for recording source edits suggested by diagnostics and optionally applying them to the grammar file.
- Important APIs/data structures: `fixits_register`, `fixits_run`, `fixits_empty`, and `fixits_free`.
- Control flow: Diagnostics register replacement edits, callers can test whether any exist, a later update mode can apply them, and teardown frees retained state.
- Dependencies: `location.h`.
- Integration points: Used from `complain.c` for deprecations and duplicate directives, and from command-line update workflows driven by `getargs`.
- Risks: The API assumes fix-it locations refer to the original file content and are applied in sorted order; callers must avoid mutating the file before `fixits_run`.
- Test/build signals: Machine-readable fix-it output and actual source rewriting are the two primary externally visible behaviors.
