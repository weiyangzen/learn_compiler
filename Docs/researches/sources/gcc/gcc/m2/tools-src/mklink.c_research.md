# Research: sources/gcc/gcc/m2/tools-src/mklink.c

## Purpose
Generates either a link command line or a C/C++ startup scaffold for Modula-2 programs from a module list file. It is effectively a specialized code generator plus path resolver for bootstrap/runtime startup.

## Important APIs/data structures
- Global state tracks target filename, mode flags, library list, gcc args, language mode, and a linked list of module names (`functList`).
- Generation functions: `ParseFileLinkCommand`, `ParseFileStartup`, `GeneratePrototypes`, `GenerateInitCalls`, `GenerateFinishCalls`.
- Search helpers: `FindObject`, `FindSource`, `IsExists`.
- Input machinery: buffered `GetChar`, `PutChar`, `CopyUntilEolInto`, `PushBack`, plus several unused parsing helpers left from a more general scanner.

## Control flow
- `main` parses CLI flags such as `-l`/`-s`, profiling flags, `--lib`, `--main`, `--name`, and language mode.
- `ParseFile` opens the module-list file on stdin, redirects stdout to the requested output file, and dispatches to link-command or startup generation.
- In link mode, it prints compiler/linker flags and resolves each non-comment module name to an object file via `M2PATH`.
- In startup mode, it collects module names, emits init/fini prototypes, then emits a `main` function that initializes modules in order and finalizes them in reverse order.

## Dependencies
- Includes `config.h` and `system.h`; uses low-level file APIs (`open`, `read`, `creat`, `close`) and `stat`.
- Consumes environment variables `CC`, `LDFLAGS`, `CFLAGS`, and `M2PATH`.

## Integration points
- Closely related to the bootstrap `main.cc` pattern under `m2/pge-boot`.
- Produces the static startup scaffolding referenced by `m2rts.h` comments.

## Risks
- Heavy reliance on global mutable state and raw buffers increases maintenance risk.
- `FindSource` reports "Expecting file descriptor value of 1" even though it is checking stdin setup; the diagnostic is misleading.
- Many helper functions and parser primitives are present but unused in the visible generation path, which increases noise and the chance of stale behavior.

## Test/build signals
- Strong signals are successful generation of valid link lines and compilable startup sources for representative module lists.
- Runtime validation should confirm init order, reverse fini order, and object lookup through `M2PATH`.
