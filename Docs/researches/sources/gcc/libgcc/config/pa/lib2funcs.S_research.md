# Research: sources/gcc/libgcc/config/pa/lib2funcs.S

## Purpose
This assembly file provides PA-RISC helper code for calling unbound dynamic functions from GDB and for out-of-line runtime prologue/epilogue support.

## Important APIs/Data Structures
The exported entry is `__gcc_plt_call`. It references the millicode import `$$dyncall` conceptually but inlines the necessary call setup instead of delegating. The routine expects the desired import stub address in `%r22` and normal call arguments in `%r26`-`%r23` and stack slots.

## Control Flow
`__gcc_plt_call` saves the unusual incoming return address from `%r31`, examines the target descriptor in `%r22`, normalizes it if needed, loads the actual entry address and linkage table pointer, switches the appropriate space register, branches to the target indirectly, reloads the saved return address, and then performs an intra-space return because the return target is on the stack.

## Dependencies
It depends on PA assembler directives, space-register manipulation, import-stub layout, and the PA calling convention distinction between `%r31` and `%r2` for this special path.

## Integration Points
This helper is useful when debugger or runtime code must call through PA import stubs or unresolved dynamic entries in a controlled way without open-coding all of the ABI mechanics.

## Risks
The routine is highly ABI-specific and sensitive to descriptor format, space-register handling, and return-address conventions. Any mismatch with the import stub format or caller expectations would lead to wrong-space branches or broken returns.

## Test/Build Signals
Signals include successful assembly for PA toolchains and debugger/runtime tests that call imported functions through `__gcc_plt_call` and return correctly across spaces.
