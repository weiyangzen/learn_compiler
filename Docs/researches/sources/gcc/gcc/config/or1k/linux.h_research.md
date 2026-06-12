# Research: sources/gcc/gcc/config/or1k/linux.h

## Purpose
This header defines Linux-specific driver and assembler behavior for the OpenRISC target, especially preprocessor thread flags, dynamic-linker paths, and Linux linker policy.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `GLIBC_DYNAMIC_LINKER` is `/lib/ld-linux-or1k.so.1`.
- `MUSL_DYNAMIC_LINKER` is overridden to `/lib/ld-musl-or1k.so.1`.
- `CPP_SPEC` defines `_REENTRANT` under `-pthread`.
- `LINK_SPEC` handles `-static`, `-shared`, `-symbolic`, `-rdynamic`, normal dynamic-linker insertion, and `-static-pie` with `--no-dynamic-linker -z text`.
- `TARGET_ASM_FILE_END` is set to `file_end_indicate_exec_stack`.

## Control flow
This header is declarative. During driver command construction, GCC expands `CPP_SPEC` and `LINK_SPEC` based on user flags:
- `-pthread` adds `_REENTRANT`
- non-static, non-shared links get a dynamic linker selected through `GNU_USER_DYNAMIC_LINKER`
- `-static-pie` forces a fully static PIE link with no dynamic linker

At asm-file finalization, GCC calls `file_end_indicate_exec_stack`, which emits exec-stack metadata for Linux toolchains.

## Dependencies
- Assumes `elfos.h` or equivalent GNU userland target support has already been included, as stated by the file comment.
- Depends on GNU user target macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS` and `GNU_USER_DYNAMIC_LINKER`.

## Integration points
- Extends the generic OR1K target for Linux userland builds.
- Interacts with libc selection by defining both glibc and musl dynamic-linker paths.
- Connects assembly output to Linux exec-stack note emission.

## Risks
- Correctness depends on the surrounding GNU userland headers defining `GNU_USER_DYNAMIC_LINKER` consistently with the chosen libc.
- Hard-coded loader paths can drift from distro conventions.
- The `CPP_SPEC` only addresses `_REENTRANT`; if Linux threading semantics for OR1K need additional flags, they must be added elsewhere.

## Test/build signals
- Build signal is successful Linux-target GCC configuration for OR1K.
- Behavioral signals include correct linker command lines for glibc/musl, proper handling of `-static-pie`, and emitted exec-stack markers.
