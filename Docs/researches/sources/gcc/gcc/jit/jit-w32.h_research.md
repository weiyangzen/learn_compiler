# Research: sources/gcc/gcc/jit/jit-w32.h

## Purpose
`jit-w32.h` declares the small Windows-specific helper surface used by libgccjit’s portable code. It isolates the two Windows helpers that other JIT internals need: formatted last-error reporting and secure temporary-directory creation.

## Important APIs/Data Structures
- `extern void print_last_error(void);`
- `extern char *win_mkdtemp(void);`
- The header also pulls in `windows.h` with `WIN32_LEAN_AND_MEAN` to keep the import set smaller.

## Control Flow
The header itself has no runtime behavior. It simply exposes the Win32 helper entry points so POSIX-neutral code such as `jit-result.cc` and `jit-tempdir.cc` can dispatch to Windows implementations when `_WIN32` is defined.

## Dependencies
- Includes `config.h`.
- Includes `windows.h` with `WIN32_LEAN_AND_MEAN`.
- Names are placed in `namespace gcc::jit`, matching the rest of the internal JIT codebase.

## Integration Points
- Included only in Windows build paths.
- Bridges general JIT infrastructure with the Windows-specific implementation in `jit-w32.cc`.

## Risks
- There are no header guards in this file, so correctness depends on include discipline or `#pragma once`-free repeated includes being harmless in this context.
- Because the functions expose raw C-style interfaces, ownership of the returned buffer from `win_mkdtemp` remains implicit.

## Test/Build Signals
- Successful Windows compilation is the primary signal for this header.
- The missing include guard is a structural detail worth watching if include patterns expand.
- Runtime verification lives in the `jit-w32.cc` implementation rather than here.
