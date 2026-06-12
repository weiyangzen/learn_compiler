# Research: sources/gcc/libgcc/config/xtensa/lib1funcs.S

## Purpose
This is the main Xtensa libgcc assembly source for integer helpers and bit primitives, and it also serves as the inclusion host for the Xtensa soft-float single- and double-precision implementations.

## Important APIs/Data Structures
Primary exported helpers include `__mulsi3`, `__umulsidi3`, `__clrsbsi2`, `__clzsi2`, `__ctzsi2`, `__ffssi2`, `__udivsi3`, `__divsi3`, `__umodsi3`, `__modsi3`, `__ashldi3`, `__ashrdi3`, `__lshrdi3`, `__bswapsi2`, and `__bswapdi2`, plus all float helpers brought in from `ieee754-df.S` and `ieee754-sf.S`. Important support artifacts are the macro layer (`do_abs`, `do_addx2/4/8`, `leaf_entry`, `leaf_return`, `do_nsau`) and the lookup table object `__nsau_data`.

## Control Flow
Almost every routine is compiled conditionally based on `L_*` selectors and hardware-feature macros. The file prefers native instructions when available (`mull`, `mul16u`, `quou`, `quos`, `remu`, `rems`, `nsa`) and otherwise falls back to explicit software loops such as the unrolled shift/add multiply and test-subtract division sequences.

`__umulsidi3` is especially representative: it chooses among hardware high-half multiply, 16-bit chunking, MAC16 sequences, or a local helper kernel `.Lmul_mulsi3` with a custom ABI on CALL0 targets. The file ends by including the two IEEE-754 implementation sources, making this translation unit the umbrella container for most Xtensa libgcc helper logic.

## Dependencies
Dependencies center on `xtensa-config-builtin.h` and its feature macros (`XCHAL_HAVE_WINDOWED`, `XCHAL_HAVE_MUL32`, `XCHAL_HAVE_DIV32`, `XCHAL_HAVE_LOOPS`, and others). The file also depends on Xtensa ABI conventions, including the distinction between windowed and CALL0 calling sequences.

## Integration Points
Xtensa GCC backends emit calls to these helpers whenever target instructions or code-size policies require runtime support. The included IEEE-754 files mean this one source ties together integer helper selection, feature probing, and the floating-point runtime surface.

## Risks
The file has a large combinatorial configuration space, especially around multiply/divide hardware and ABI mode. The local helper ABI for CALL0 no-multiply cases and the direct inclusion of the floating-point sources both increase coupling and make small edits easy to get wrong.

## Test/Build Signals
The emitted `.note.GNU-stack` section on Linux is a useful build hygiene signal. Beyond that, validation must come from broad Xtensa libgcc regression coverage over integer math, bit operations, endianness-sensitive helpers, and the float routines pulled in by inclusion.
