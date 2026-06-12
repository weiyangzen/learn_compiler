# Research: sources/gcc/config/dfp.m4

## Purpose
`dfp.m4` controls whether GCC enables the decimal floating-point C extension and which decimal format variant to use.

## Important APIs/data structures
It defines `GCC_AC_ENABLE_DECIMAL_FLOAT`. Important variables are `enable_decimal_float` and `default_decimal_float`, with the final exported substitution being `enable_decimal_float`.

## Control flow
The macro parses `--enable-decimal-float={no,yes,bid,dpd}` and validates the value. Without an explicit option, it enables decimal float only for a whitelist of supported targets and warns otherwise. A second case chooses the default encoding format: x86 and AArch64 use BID when enabled, while other supported targets default to DPD. Even when disabled, `default_decimal_float` is set so dependencies such as `libdecnumber` remain well-defined.

## Dependencies
It depends on canonical target triples and Autoconf argument parsing.

## Integration points
The substituted `enable_decimal_float` value informs generated makefiles and source conditionals that control decimal-float runtime and front-end support.

## Risks
Target support is maintained by a hardcoded whitelist, so missing or outdated triples can silently disable a feature that newer targets support. The distinction between `enable_` and `default_` variables is also easy to misuse downstream.

## Test/build signals
Signals are configure warnings or errors around unsupported values, and resulting make/config variables showing `bid`, `dpd`, `yes`, or `no` as expected for the target.
