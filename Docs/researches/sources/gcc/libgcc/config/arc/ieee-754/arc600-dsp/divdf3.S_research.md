# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-dsp/divdf3.S

## Purpose
Implements `__divdf3` for ARC600 DSP-class targets as a hand-written IEEE-754 double-precision software divide routine. It computes `b / x` by building an approximate reciprocal from a table, refining it with a Newton-Raphson step, multiplying by the dividend, and then performing late rounding and denormal handling.

## Important APIs/Data Structures
Exports `__divdf3` and uses the local debug alias pattern that can compare against `__divdf3_c` when the file is built in debug mode. The file embeds a 64-entry `.Ldivtab` coefficient table and relies on register naming/macros from `../arc-ieee-754.h` plus DSP accumulator aliases `mlo`, `mhi`, `mul64`, and `mulu64`.

## Control Flow
Entry code extracts divisor exponent/fraction, indexes `.Ldivtab`, computes a seed reciprocal, and branches into `.Ldenorm_dbl1` if the divisor is subnormal or zero. The main path normalizes operands, performs reciprocal refinement and quotient construction, then either returns immediately on safe rounding or falls through to an exact-rest check that resolves borderline rounding, overflow, and denormal results through labels such as `.Linf_NaN`, `.Lret0_2`, and `.Linf_denorm`.

## Dependencies
Depends on `arc-ieee-754.h` for calling convention register aliases, endian-sensitive double-word layout, and multiply opcode selection. The embedded table duplicates the role of `divtab-arc-df.c` output rather than linking to external data.

## Integration Points
This body is pulled into [`sources/gcc/libgcc/config/arc/lib1funcs.S`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgcc/config/arc/lib1funcs.S) when ARC600 DSP soft-float support is selected. It provides the libgcc helper that GCC emits for double division on ARC targets lacking a hardware FP divide path.

## Risks
The algorithm is tightly scheduled around DSP accumulator semantics, so small instruction changes can break hidden latency assumptions or rounding behavior. Special-case behavior for NaN, infinity, zero divisors, and subnormals is split across many local labels, which makes maintenance error-prone and easy to regress silently.

## Test/Build Signals
The disabled debug block shows the intended oracle: compare the assembly result with `__divdf3_c` and abort on mismatch except for accepted NaN encodings. Build-time selection happens through preprocessor conditions in `lib1funcs.S`, so target-feature matrix testing needs ARC600 DSP configurations plus denormal, `0/0`, `x/0`, `Inf/Inf`, and borderline-rounding cases.
