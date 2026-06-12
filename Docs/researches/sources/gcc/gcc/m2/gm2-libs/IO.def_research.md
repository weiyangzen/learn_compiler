# Research: sources/gcc/gcc/m2/gm2-libs/IO.def

## Purpose

The definition module exposes the public interface for `IO`. The header summary describes it as: IO.def provides Read, Write, Errors procedures mapping onto 0, 1 and 2.

## Important APIs/Data Structures

- `Read`: `PROCEDURE Read (VAR ch: CHAR) ;`
- `Write`: `PROCEDURE Write (ch: CHAR) ;`
- `Error`: `PROCEDURE Error (ch: CHAR) ;`
- `UnBufferedMode`: `PROCEDURE UnBufferedMode (fd: INTEGER; input: BOOLEAN) ;`
- `BufferedMode`: `PROCEDURE BufferedMode (fd: INTEGER; input: BOOLEAN) ;`
- `EchoOn`: `PROCEDURE EchoOn (fd: INTEGER; input: BOOLEAN) ;`

## Control Flow

The `.def` file does not show implementation internals, so control flow must be inferred from call sequencing. Consumers invoke exported procedures such as `Read`, `Write`, `Error`, `UnBufferedMode`, `BufferedMode`, `EchoOn`; any branching, buffering, storage management, or error propagation happens in the unseen implementation module or compiler runtime behind this interface.

## Dependencies

- No `FROM ... IMPORT ...` dependencies are declared in the definition module.

## Integration Points

- The explicit export list marks this file as a stable surface that other gm2-libs modules or compiler-generated code can bind to directly.

## Risks

- The definition alone does not expose invariants or failure modes, so callers have to infer preconditions from naming and parameter types.

## Test/Build Signals

The module uses explicit export lists rather than implicit whole-module visibility in some cases, which is a useful signal for API stability. The `.def` file itself does not include standalone test hooks, so confidence has to come from consumer modules, compiler-generated code paths, or runtime integration tests.
