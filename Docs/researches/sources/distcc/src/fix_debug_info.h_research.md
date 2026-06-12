# Research: sources/distcc/src/fix_debug_info.h

## Purpose
- Declares the debug-path rewriting helper used to post-process compiled objects.

## Important APIs/Data Structures
- Exports one function: `dcc_fix_debug_info(const char *path, const char *client_path, const char *server_path)`.
- No structs, enums, or configuration macros are defined here.

## Control Flow
- Declarative only. The implementation in `fix_debug_info.c` performs an ELF section scan and in-place string replacement.

## Dependencies
- Self-contained header.
- The actual behavior depends on platform facilities such as `<elf.h>` and memory mapping in the implementation.

## Integration Points
- Meant to be called after compilation when debug metadata contains server-local path prefixes.
- Also supports a standalone utility build because the implementation contains a `main`.

## Risks
- The terse signature hides an important invariant from callers: replacement is only reliable when both paths have equal length.
- No contract text here explains whether failure is fatal or best-effort.

## Test/Build Signals
- Simple public contract with one exported symbol.
- Any test coverage has to come from integration or standalone invocation rather than header-only checks.
