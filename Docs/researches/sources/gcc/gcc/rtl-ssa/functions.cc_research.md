# Research: sources/gcc/gcc/rtl-ssa/functions.cc

## Purpose
- Implements top-level `function_info` lifecycle logic: construction, initialization, whole-function printing, and phi simplification after initial SSA build.

## Important APIs/Data Structures
- `function_info::function_info` and destructor: own the main and temporary obstacks and trigger initial SSA construction.
- `init_function_data`: resets per-function state before a full rebuild.
- `simplify_phi_setup`, `simplify_phi_propagate`, and `simplify_phis`: reduce redundant phis and propagate widened modes.
- `print`, `pp_function`, `dump`, and `debug`: top-level introspection surface for a function’s RTL SSA form.

## Control Flow
1. The constructor configures both obstacks with explicit alignment, records their start markers, then calls `init_function_data`, `process_all_blocks`, and `simplify_phis`.
2. `init_function_data` resets UID counters, block/instruction list heads, register-definition storage, and the free-phi cache.
3. `simplify_phis` allocates temporary arrays for phi assumptions and UID indexing, performs an optimistic setup pass, iterates worklists until propagated phi assumptions stabilize, and replaces phis that collapse to one value.
4. The destructor asserts that temporary change-attempt memory has been released, then frees both obstacks wholesale.

## Dependencies
- Includes only the core RTL SSA internals and GCC RTL/dataflow headers; all block and instruction construction is delegated to methods implemented in other listed files.
- Uses generic algorithms and containers through `INCLUDE_ALGORITHM`, `INCLUDE_FUNCTIONAL`, and `INCLUDE_ARRAY`.

## Integration Points
- The constructor is the mandatory entrypoint for creating a usable RTL SSA model; every consumer of `function_info` depends on the sequencing here.
- Phi simplification consumes the structural results of `blocks.cc` and the access/use APIs from `accesses.h`.
- The top-level printer delegates to `pp_ebb`, so it is the external debugging façade for the entire subsystem.

## Risks
- Construction is eager: if any lower-level phase leaves inconsistent state, users cannot obtain a partially-built `function_info`.
- Phi simplification uses optimistic assumptions plus deferred propagation; bugs here could silently redirect uses rather than merely leaving redundant phis in place.
- The temporary obstack discipline is assertion-based, so leaks in change-attempt code are likely to show up only in checking/debug scenarios.

## Test/Build Signals
- The destructor’s explicit assertion on temporary-obstack cleanliness is a strong invariant check for mutation clients.
- `simplify_phis` contains checking-only transitive-closure validation, showing that phi simplification is expected to be stress-tested in checking builds.
- Since the constructor automatically builds SSA, any consumer that instantiates `function_info` transitively tests this file.
