# Research: sources/gcc/gcc/m2/pge-boot/GIO.h

## Purpose
`GIO.h` declares the compact public interface for character I/O on standard descriptors and for toggling terminal buffering/echo behavior. It is the API surface implemented by `GIO.cc`.

## Important APIs/Data Structures
- There are no public structs or opaque handles.
- Character I/O APIs: `IO_Read`, `IO_Write`, `IO_Error`.
- Terminal-mode APIs: `IO_UnBufferedMode`, `IO_BufferedMode`, `IO_EchoOn`, `IO_EchoOff`.
- All mode-control functions take a raw Unix `int fd` plus a boolean `input` flag, which tells the implementation whether to apply input-side or output-side `tcsetattr` timing.

## Control Flow
- Interface-level use is straightforward:
  - use `IO_Read`/`IO_Write`/`IO_Error` for standard character traffic;
  - optionally switch a descriptor into raw/unbuffered mode before interactive reads or writes;
  - optionally toggle echo around password-style input;
  - restore buffered mode when done.
- The header exposes no explicit state object, so any mode state is internal to the implementation and process-global rather than caller-owned.

## Dependencies
- The header depends only on `<stdbool.h>` and the generated `PROC` macro definitions.
- Symbol visibility is controlled through `_IO_C` / `EXTERN`, with `extern "C"` support for C++ linkage.

## Integration Points
- `GIO.cc` is the implementation behind this header.
- The API shape complements `GFIO.h`: `GIO` gives a simple character/terminal facade, while `GFIO` provides the underlying buffered file abstraction.
- Callers that already manage Unix descriptors can integrate terminal mode changes directly through this header without exposing the rest of `GFIO`.

## Risks
- The interface is intentionally minimal, so there is no explicit error reporting channel for termios failures or EOF conditions beyond what `IO_Read` returns through the character pointer.
- Because mode control is by raw fd, callers can easily affect process-global terminal state incorrectly if they use the wrong descriptor or fail to restore buffered mode.
- The distinction between `input=true` and `input=false` is subtle but operationally important for attribute-application timing.

## Test/Build Signals
- The header is generated from `IO.def`, signaling a stable generated ABI rather than manual interface design.
- Verification in this subset depends on linkage against `GIO.cc`, `GFIO`, and the termios/errno wrapper layers referenced there.
- The small API surface suggests this module is meant as a compatibility layer for simple Modula-2 `Read`/`Write` semantics over the lower-level runtime.
