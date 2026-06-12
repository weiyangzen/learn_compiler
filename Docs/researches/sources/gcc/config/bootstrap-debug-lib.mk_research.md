# Research: sources/gcc/config/bootstrap-debug-lib.mk

## Purpose
`bootstrap-debug-lib.mk` checks that target libraries built during stage3 would generate equivalent code if compiled with `-g0`.

## Important APIs/data structures
It uses `STAGE1_TFLAGS += -g0 -fcompare-debug=`, `STAGE2_TFLAGS += -fcompare-debug=`, `STAGE3_TFLAGS += -fcompare-debug=-g0`, and `do-compare = .../compare-debug`.

## Control flow
The fragment targets library builds rather than host compiler objects. It forces target-library compare-debug variations across stages and compares outputs with `compare-debug`.

## Dependencies
It depends on target-library build rules consuming `TFLAGS`, GCC `-fcompare-debug`, and the compare script.

## Integration points
Typically combined with other debug bootstrap fragments for fuller coverage of both host tools and target runtime libraries.

## Risks
Library build flags differ from host compiler flags, so this mode can expose target-specific breakage or spurious differences, especially on platforms where debug defaults are unusual.

## Test/build signals
Signals are target-library compile lines showing the staged `-fcompare-debug` variants and successful compare-debug script execution.
