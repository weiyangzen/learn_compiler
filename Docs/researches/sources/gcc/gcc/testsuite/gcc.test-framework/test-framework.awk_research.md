# Research: sources/gcc/gcc/testsuite/gcc.test-framework/test-framework.awk

## Purpose
This AWK script post-processes `gcc.sum` for the `gcc.test-framework` self-tests. It filters known noisy PASS lines, interprets suffix conventions like `exp-P` and `exp-XF`, and emits a compact pass/fail summary for directive-harness validation.

## Important APIs/Data Structures
Its public interface is standard AWK processing over summary lines plus the helper functions `pass`, `fail`, and `ignore`. Internal state is minimal: `skip` gates the relevant region of the summary, while `passes` and `fails` accumulate the final totals.

## Control Flow
The script ignores everything until the `Running.*test-frame` marker, suppresses known incidental lines with a sequence of regular-expression guards, then classifies PASS/FAIL/XPASS/XFAIL/UNSUPPORTED lines by filename suffix. Anything that survives the special cases and does not match the expected suffix logic is counted as an unexpected failure.

## Dependencies
It depends on the textual shape of `gcc.sum`, GCC self-test filename conventions, and an AWK implementation with standard regex and `printf` support. No project-internal libraries are imported.

## Integration Points
The script is the reporting side of the GCC test-framework self-tests: the tiny `dg-*` source files generate harness outcomes, and this AWK layer decides whether those outcomes match the encoded expectation class.

## Risks
The logic is tightly coupled to current summary wording and filename conventions. A new PASS line shape, renamed test bucket, or additional harness noise can produce false failures until the ignore patterns are updated.

## Test/Build Signals
The build signal is the script output itself: it prints each unexpected line prefixed with `fail`, then ends with a synthetic `=== Test Framework Summary ===` block and pass/failure counts.
