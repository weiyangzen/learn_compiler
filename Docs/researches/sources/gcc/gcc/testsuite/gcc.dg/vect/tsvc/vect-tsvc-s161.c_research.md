# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/tsvc/vect-tsvc-s161.c

## Purpose
This file is a TSVC vectorization benchmark entry for `s161`. It initializes shared benchmark arrays, runs the kernel repeatedly to amplify optimizer behavior, and returns a checksum or accumulator so the test harness can validate that vectorization preserves semantics. The inline commentary frames the case as control flow, tests for recognition of loop independent dependences.

## Important APIs/Data Structures
- Kernel entrypoint `s161(struct args_t *func_args)` follows the TSVC harness contract.
- TSVC harness calls: `initialise_arrays`, `dummy`, `calc_checksum`, `init`, `run`.
- Shared benchmark data and constants: `a`, `b`, `c`, `d`, `e`, `aa`, `bb`, `cc`, `LEN_1D`, `iterations`, `real_t`, `struct args_t`.
- Visible call surface in the source: `initialise_arrays`, `dummy`, `calc_checksum`, `init`, `run`.

## Control Flow
`main` initializes the TSVC runtime state with `init`, then dispatches `s161` through `run`. Inside `s161`, `initialise_arrays(__func__)` resets the shared inputs before the timed/repeated loop nest executes. Each outer repetition ends with `dummy(...)`, which prevents dead-code elimination and preserves observable side effects for the benchmark arrays. The function exits through `calc_checksum(__func__)` when the kernel writes arrays, or returns the live reduction/scalar result directly when the kernel computes a scalar accumulator.

Observed structural signals: 2 `for` loop(s); 1 conditional branch(es); 2 return site(s).

## Dependencies
- `tsvc.h` for shared TSVC array declarations, benchmark constants, `real_t`, and harness helpers.
- Effective-target gates: `dg-require-effective-target vect_float`.
- Compiler-option dependencies: `dg-additional-options "--param vect-epilogues-nomask=0"`.

## Integration Points
- Registers the `s161` kernel with the shared TSVC `run` harness via the string name used for logging and checksum selection.
- Participates in the DejaGnu `gcc.dg/vect/tsvc` suite through `dg-final` scan directives that inspect the vectorizer dump for this single kernel.

## Risks
- The expected result already carries an `xfail` condition, so target-specific vectorizer differences are known and may hide regressions or newly fixed behavior.
- Benchmark semantics rely on `dummy(...)` to keep memory updates live; changing or removing that barrier could invalidate the optimization signal.
- The loop body intentionally uses non-trivial dependence or addressing patterns, making it sensitive to alias analysis, alignment reasoning, and target-specific vector support.

## Test/Build Signals
- Front-end/test driver setup: `dg-additional-options "--param vect-epilogues-nomask=0"`; `dg-require-effective-target vect_float`.
- Expected pass/fail signals: `dg-final { scan-tree-dump "vectorized 1 loops" "vect" { xfail { { ! aarch64_sve } && { ! riscv_v } }  } }`.
- Runtime signal: the TSVC harness consumes the returned checksum or scalar result to confirm the kernel still computes the expected value.
