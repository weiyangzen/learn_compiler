# Research: sources/gcc/config/bootstrap-debug.mk

## Purpose
`bootstrap-debug.mk` enables the lightweight compare-debug bootstrap that verifies debug-info toggling does not affect generated object code.

## Important APIs/data structures
It adds `-gtoggle` to `STAGE2_CFLAGS` and defines `do-compare` as `contrib/compare-debug`.

## Control flow
Stage2 is compiled with toggled debug generation, then the normal bootstrap compare step uses `compare-debug` to confirm object-code stability. Unlike the lean variant, it avoids extra recompilation.

## Dependencies
It depends on GCC support for `-gtoggle` and the `compare-debug` helper script.

## Integration points
This is a selectable `BUILD_CONFIG` fragment for cheaper compare-debug coverage.

## Risks
It is narrower than the lean or big variants, so some compare-debug issues may not be detected. It also assumes stage1 can compile stage2 cleanly without debug info.

## Test/build signals
Signals are stage2 commands containing `-gtoggle` and compare steps invoking `compare-debug`.
