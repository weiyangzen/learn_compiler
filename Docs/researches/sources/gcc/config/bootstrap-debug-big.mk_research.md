# Research: sources/gcc/config/bootstrap-debug-big.mk

## Purpose
`bootstrap-debug-big.mk` performs a larger-space, faster compare-debug bootstrap by retaining final RTL dumps from multiple stages.

## Important APIs/data structures
It adds `-fdump-final-insns` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and sets `do-compare = $(SHELL) $(srcdir)/contrib/compare-debug $$f1 $$f2`.

## Control flow
During bootstrap, stage2 and stage3 compilers emit final instruction dumps. Instead of recompiling during compare, the top-level compare rule calls `contrib/compare-debug` on saved outputs.

## Dependencies
It depends on GCC dump support, the `compare-debug` helper script, and enough disk space to retain all dumps.

## Integration points
This fragment plugs into the bootstrap compare mechanism via `do-compare`.

## Risks
The file explicitly trades space for speed. Large dump retention can inflate disk usage significantly, and compare behavior depends on dump determinism.

## Test/build signals
Signals include generated `*.final`-style dumps in stage directories and compare steps invoking `contrib/compare-debug`.
