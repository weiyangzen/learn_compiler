# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/debug-3.c

## Purpose
- Exercises debugger-visible movement of vector values from local variables, through typed pointer parameters, into global vector variables.
- Compared with `debug-2.c`, it adds assignment operations so both argument and destination states can be inspected.

## Important APIs and Data Structures
- Each global vector kind (`u8`, `s8`, `b8`, `u16`, `s16`, `b16`, `u32`, `s32`, `b32`, `f32`, `p16`) has a matching setter function.
- Each setter takes a pointer to one vector type and assigns `*p` into the corresponding global.

## Control Flow
- `main()` constructs local vector variables with explicit literals, then calls every setter with the address of the matching local.
- The file therefore covers local variable initialization, pointer parameter passing, dereference, and global assignment for all common VMX data classes.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with debug info for locals, parameters, globals, and vector assignments.
- It is a natural follow-on to `debug-2.c`, which only exposes preinitialized globals and typed parameters.

## Risks
- No runtime assertions compare the resulting globals to the inputs.
- The test is only as strong as the debugger-based inspection or testsuite machinery that consumes the emitted metadata.

## Test and Build Signals
- Successful execution to `return 0` is expected; the meaningful artifact is the emitted symbol and location information.
