# Research: sources/gcc/libgcc/config/avr/libf7/libf7-asm-object.mk

## Purpose
This make fragment generates per-module assembly object rules for LIBF7 from the single source `libf7-asm.sx`. Like other libgcc iterator fragments, it is included repeatedly and emits one object rule per pending assembly module.

## Important APIs/Data Structures
- Iterator state: `iter-items`, `iter-labels`, local `o`, and `$o-label`.
- Pattern rule: `f7_asm_$o$(objext): f7_asm_%$(objext): $(libf7)/libf7-asm.sx`.
- Compile selector: `-DF7MOD_$($*-label)_ $(F7_ASM_FLAGS)`.
- Shared build rule: `f7_asm_$(o)_s$(objext): f7_asm_%_s$(objext): $(libf7)/libf7-asm.sx`.

## Control Flow
Each inclusion consumes one item from `iter-items` and one matching logical label from `iter-labels`, then emits a normal object rule and, conditionally, a shared-object rule. The selected label is encoded into a preprocessor symbol `F7MOD_<label>_`, which the assembly source uses to include only the requested implementation fragment.

## Dependencies
- Depends on the outer make logic to initialize `iter-items` and `iter-labels`.
- Depends on `$(libf7)/libf7-asm.sx`, `$(gcc_compile)`, `$(gcc_s_compile)`, `$(objext)`, and `$(F7_ASM_FLAGS)`.
- Assumes `libf7-asm.sx` is structured as a multi-module source gated by `F7MOD_*` macros.

## Integration Points
- It is the build-system companion to the `F7_ASM_PARTS` list in `libf7-common.mk`.
- The fragment’s object naming convention `f7_asm_<part>.o` lines up with the module categories described by `f7-wraps.h` and the inline-asm declarations in `libf7.h`.

## Risks
- Iterator misalignment would build a valid object with the wrong `F7MOD_*` definition.
- The rule assumes every requested label exists in `libf7-asm.sx`; stale part lists would fail at link time as missing symbols or produce empty objects.
- Shared and non-shared object naming must stay parallel to avoid subtly different library contents.

## Test/Build Signals
- Successful builds should produce many small `f7_asm_*` objects from one assembly source.
- The `F7MOD_..._` selector in the compile line is the primary signal that the assembly source is designed for sliced compilation.
- `F7_ASM_FLAGS` shows assembly-specific tuning is centralized outside this fragment.
