# Research: sources/gcc/gcc/m2/mc-boot/GStdIO.cc

## Purpose
`GStdIO.cc` provides generic character input and output indirection for the runtime. Higher-level modules call `StdIO_Read` and `StdIO_Write` instead of binding directly to one backend forever.

## Important APIs/Data Structures
The file defines callback wrappers `StdIO_ProcWrite` and `StdIO_ProcRead`, plus fixed-depth stacks `StackW` and `StackR` with pointer indices `StackWPtr` and `StackRPtr`. Exported operations read/write a character, push/pop alternate handlers, and query the current handler.

## Control Flow
`StdIO_Read` and `StdIO_Write` dispatch to the top-of-stack callbacks. `PushOutput`/`PushInput` increment the corresponding stack and store a new callback, while `PopOutput`/`PopInput` restore the previous handler and fatally HALT if asked to pop the base handler. `_M2_StdIO_init` seeds both stacks with the default `IO_Write` and `IO_Read` implementations.

## Dependencies
This module depends on `Gmcrts`, `GIO`, and `GM2RTS`.

## Integration Points
`GStrIO.cc` uses this abstraction for all line/string I/O, and `GPushBackInput.cc` temporarily swaps output handlers so diagnostics go to stderr. The stack model allows scoped redirection without changing every consumer.

## Risks
State is global and not synchronized. Stack depth is fixed at `MaxStack = 40`, and overflow or underflow is fatal. The generated code also contains unreachable `ReturnException(...)` remnants after fatal paths, which are harmless but noisy.

## Test/Build Signals
Initialization is nontrivial because it must install working default callbacks. Useful tests include nested push/pop redirection, underflow/overflow behavior, and verifying that redirected writes reach the expected backend.
