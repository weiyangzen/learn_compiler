# Research: sources/gcc/gcc/ada/exit.c

## Purpose
Defines the global exit-status cell used by Ada command-line support so Ada code can set a process exit code without immediately terminating.

## Important APIs/Data Structures
- Global `int gnat_exit_status = 0;`
- `void __gnat_set_exit_status(int i);`
- No other structures or helpers are present.

## Control Flow
- The file is intentionally trivial: `__gnat_set_exit_status` stores its argument into `gnat_exit_status`.
- `extern "C"` guards stabilize linkage when compiled as C++.

## Dependencies
- No external headers beyond C++ linkage guards.
- Semantic dependency on binder/runtime code that later reads `gnat_exit_status` and exits accordingly.

## Integration Points
- Comment ties the symbol directly to `Ada.Command_Line.Set_Exit_Status`.
- The value is consumed elsewhere in the GNAT runtime or binder-generated main sequence.

## Risks
- Global mutable state is process-wide and unsynchronized.
- By itself it does not enforce exit; consumers must remember to honor the stored status.

## Test/Build Signals
- Makefile rule lists `exit.o : adaint.h exit.c`, showing it is part of the standard Ada support objects.
- Practical verification is an Ada program that sets exit status and confirms the process terminates with the recorded code.
