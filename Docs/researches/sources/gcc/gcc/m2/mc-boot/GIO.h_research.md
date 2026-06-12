# Research: sources/gcc/gcc/m2/mc-boot/GIO.h

## Purpose
`GIO.h` declares the standard-stream I/O interface for the generated Modula-2 `IO` module.

## Important APIs/data structures
- Declares character I/O calls `IO_Read`, `IO_Write`, and `IO_Error`.
- Declares terminal-mode controls `IO_UnBufferedMode`, `IO_BufferedMode`, `IO_EchoOn`, and `IO_EchoOff`.
- The header does not expose any runtime data structures; descriptor state remains private to `GIO.cc`.

## Control flow
- The interface separates plain character I/O from terminal configuration, reflecting the implementation split between `GFIO`-backed buffered operations and `termios` state changes.
- The `input` boolean on mode/echo functions reveals that callers can request appropriate `tcsetattr` timing for input versus output flows.

## Dependencies
- Includes `config.h`, `system.h`, and `<stdbool.h>`.
- Uses the standard generated `_IO_C` / `EXTERN` declaration scheme.

## Integration points
- Programs and runtime modules that want simple standard I/O include this header instead of using `GFIO` directly.
- Terminal-control code reaches the implementation via this ABI rather than consuming `Gtermios`.

## Risks
- The narrow API hides whether operations are buffered, raw, retried, or stateful; callers need to understand the implementation contract to avoid mixed-mode surprises.
- Because only character operations are exposed, higher-level consumers needing strings or files must combine this interface with other runtime modules.

## Test/build signals
- The header is small but sits on an important integration boundary: build correctness depends on symbol linkage to both `GFIO` and `termios` support in the runtime.
