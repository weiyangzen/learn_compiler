# Research: sources/gcc/libgcc/config/avr/libf7/libf7-c-object.mk

## Purpose
This make fragment generates per-module C object rules for LIBF7 from the single source `libf7.c`. It mirrors the assembly object generator but targets the C implementation partitions.

## Important APIs/Data Structures
- Iterator state: `iter-items`, `iter-labels`, local `o`, and `$o-label`.
- Pattern rule: `f7_c_$o$(objext): f7_c_%$(objext): $(libf7)/libf7.c`.
- Compile selector: `-DF7MOD_$($*-label)_ $(F7_C_FLAGS)`.
- Shared build rule: `f7_c_$(o)_s$(objext): %_s$(objext): $(libf7)/libf7.c`.

## Control Flow
On each inclusion the fragment shifts one module name and one label from the iterator lists, then emits one normal compile rule and, if shared libraries are enabled, one shared compile rule. The selected module is encoded as `F7MOD_<label>_`, which causes `libf7.c` to compile only the relevant function body or constant block.

## Dependencies
- Depends on outer make logic to populate `iter-items` and `iter-labels`.
- Depends on `$(libf7)/libf7.c`, `$(gcc_compile)`, `$(gcc_s_compile)`, `$(objext)`, and `$(F7_C_FLAGS)`.
- Assumes `libf7.c` is written as a multi-module compilation unit gated by `F7MOD_*`.

## Integration Points
- It is the build-system mechanism behind the `F7_C_PARTS` inventory in `libf7-common.mk`.
- The generated objects export the functions declared centrally in `libf7.h`.
- Its macro naming scheme must stay synchronized with the `#ifdef F7MOD_<name>_` blocks inside `libf7.c`.

## Risks
- Any mismatch between part names in make and module guards in `libf7.c` yields missing or empty objects.
- Because a single source is compiled many times, flag changes in `F7_C_FLAGS` affect all modules uniformly, which is efficient but broad in impact.
- The shared-object rule has a slightly different target pattern shape than the non-shared rule; careless edits here can break only one build mode.

## Test/Build Signals
- A successful LIBF7 build should emit many `f7_c_*` objects rather than one large `libf7.o`.
- The direct `-DF7MOD_*` compile option is the key signal connecting this file to the conditional blocks in `libf7.c`.
- `enable_shared` shows the fragment participates in both static and shared runtime builds.
