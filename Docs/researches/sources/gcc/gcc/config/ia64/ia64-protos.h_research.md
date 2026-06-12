# Research: sources/gcc/gcc/config/ia64/ia64-protos.h

## Purpose
This header is the shared declaration hub for IA-64 target hooks and helper functions used across the driver, frontend, and backend.

## Important APIs/Data Structures
- Driver/shared declaration: `ia64_except_unwind_info(struct gcc_options *)`.
- Under `RTX_CODE`, it declares expansion, reload, scheduling, atomic, prologue/epilogue, vector, and address-handling hooks such as `ia64_expand_move`, `ia64_expand_call`, `ia64_expand_atomic_op`, and `ia64_secondary_reload_class`.
- Under `TREE_CODE`, it adds builtin/frontend-facing hooks such as `ia64_expand_builtin`, `ia64_va_arg`, and assembly-output helpers.
- Unconditional declarations cover EH/profiling/debugger hooks and constants like `ia64_dconst_0_5()`.

## Control Flow
The header's only control flow is compile-time partitioning by `RTX_CODE` and `TREE_CODE`, which keeps declarations available only in compilation contexts where the relevant GCC internal types exist.

## Dependencies
It depends on a large body of IA-64 implementation code in `ia64.cc` and companion files, plus shared GCC internal types such as `rtx`, `tree`, `machine_mode`, `reg_class`, `memmodel`, and `gcc_options`.

## Integration Points
This file is where multiple subsystems meet: driver code, RTL expansion, builtin lowering, assembly output, profiling, EH, and backend initialization all rely on these prototypes. It is effectively the public internal interface of the IA-64 target port.

## Risks
Prototype drift is the main risk. Because the declarations span many subsystems and are conditionally visible, a signature mismatch can surface only in certain build modes. The breadth of the header also means stale declarations can hide dead or weakly tested integration paths.

## Test/Build Signals
The strongest signals are compile-time linkage and type-checking across the IA-64 target build. There is no local executable logic; failures show up as declaration mismatches, missing symbols, or backend/frontend integration build breaks.
