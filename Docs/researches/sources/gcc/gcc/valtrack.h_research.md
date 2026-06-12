# Research: sources/gcc/gcc/valtrack.h

## Purpose
This header declares the data structures and APIs used to track debug uses of dead registers and to preserve variable value information across RTL transformations.

## Important APIs/Data Structures
Important data structures are `dead_debug_global_entry`, `dead_debug_hash_descr`, `dead_debug_global`, `dead_debug_use`, and `dead_debug_local`. Together they model a global hash from dead pseudos to debug temporaries plus a local pending-use list. The enum `debug_temp_where` tells `dead_debug_insert_temp` whether to bind before or after an instruction and whether the binding should use the register itself or the value assigned there. Exported functions are `dead_debug_global_init`, `dead_debug_global_finish`, `dead_debug_local_init`, `dead_debug_local_finish`, `dead_debug_add`, `dead_debug_insert_temp`, and `propagate_for_debug`.

## Control Flow
Most logic is in the implementation file, but the header reveals the lifecycle: initialize global and local tracking state, record dead debug uses as they are discovered, insert temps when a suitable definition/death point is reached, and finish by promoting or resetting remaining uses. The inline hash helpers key global entries by `REGNO`.

## Dependencies
The header depends on GCC RTL types like `rtx`, `rtx_insn`, `df_ref`, `bitmap`, and `basic_block`, as well as the GCC hash-table framework through `free_ptr_hash`.

## Integration Points
RTL passes that care about preserving debug quality include this header and use its APIs to record and repair dead-register uses. The types are designed to interoperate with DF use/def chains and bitmap-based bookkeeping already common in register-related passes.

## Risks
The structures expose low-level ownership and bitmap conventions, so misuse can lead to stale DF references or incorrect rescans. The split between local and global state also matters: callers must understand when a dead register use can be substituted immediately versus deferred until a temp is inserted.

## Test/Build Signals
Validation is indirect through `valtrack.cc` behavior, RTL checking, and debug-info regression tests. The header itself mainly contributes compile-time guarantees that passes are using the intended structures and enum values.
