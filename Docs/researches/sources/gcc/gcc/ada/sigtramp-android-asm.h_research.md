# Research: sources/gcc/gcc/ada/sigtramp-android-asm.h

## Purpose
`sigtramp-android-asm.h` is an assembly-fragment include used to generate Android ARM signal trampoline code with unwind metadata.

## Important APIs/data structures
- Macro blocks `SIGTRAMP_START`, `SIGTRAMP_BODY`, and `SIGTRAMP_END`.
- String-construction helpers `STR`, `S`, `TAB`, `CR`, and `TCR`.
- The generated body saves key registers, describes unwinding with `.save`, `.pad`, and `.movsp`, then tail-calls the real signal handler.

## Control flow
The header itself emits no function directly. When included by `sigtramp-android.c`, its macros expand into top-level `asm(...)` statements that define `__gnat_sigtramp_common`.

## Dependencies
- Intended only for ARM (`__arm__`) Android builds.
- Relies on assembler directives understood by the Android/ARM toolchain.

## Integration points
- Used exclusively by `sigtramp-android.c` to synthesize the common trampoline stub.
- Implements the low-level CFI strategy referenced by the higher-level `sigtramp.h` contract.

## Risks
- Assembly/CFI directives are tightly coupled to ARM unwinder expectations.
- Because this is included as macro text, small syntax mistakes break the whole build in hard-to-debug ways.

## Test/build signals
- Build signal is successful assembly of the generated stub.
- Runtime signal is successful backtracing/unwinding through Android ARM signal frames.
