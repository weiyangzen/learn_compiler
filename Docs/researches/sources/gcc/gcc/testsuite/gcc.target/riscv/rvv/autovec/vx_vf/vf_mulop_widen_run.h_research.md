# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_mulop_widen_run.h

## Purpose
This header is the widened multiply-family runtime harness for the floating `vx_vf` tests. It fabricates deterministic narrow inputs, invokes a widened multiply-update kernel, and checks the widened result against an exact scalar reference.

## Important APIs/data structures
The contract is `N=512` together with includer-provided `T1`, `T2`, `NAME`, `OP`, `NEG`, `LIMIT`, and `TEST_RUN`. It allocates `f[N]`, `in[N]`, `out[N]`, and `out2[N]`; `out2` preserves the pre-call accumulator values so the post-call assertion can reconstruct the reference expression.

## Control flow
`main` fills all four arrays using deterministic arithmetic, inserts an empty memory-clobber inline assembly statement inside the initialization loop, and calls `TEST_RUN(T1, T2, NAME, out, in, f, N)`. After execution it asserts lane-by-lane that `out[i] == NEG(((T2) *f * (T2) in[i]) OP out2[i])`, which matches the widened kernel contract emitted by `vf_mulop.h`.

## Dependencies
This harness depends on `assert.h`, on the pointer-based widened API shape from `vf_mulop.h`, and on the caller's macro bindings for operation and sign control. It assumes `f` is treated as a pointer to the first narrow scalar element and that the generated kernel and scalar model widen operands in the same order.

## Integration points
Widened drivers such as `vf_vfwmacc-run-1-f16.c`, `vf_vfwmsac-run-1-f32.c`, and `vf_vfwnmacc-run-1-f16.c` include this header after selecting the widened operation macro. That makes the header the reusable runtime back-end for floating widen-and-accumulate RVV autovectorization coverage.

## Risks
Exact equality means the harness is intentionally strict about widening, sign application, and update order. The expression `*f` can look like a scalar typo until it is read in the context of the pointer-based widened API, and any future change in the generated kernel signature would break this harness immediately.

## Test/build signals
There are no local `dg-*` directives. The effective signal is binary: the downstream `dg-do run` test either completes cleanly or trips an `assert` if widened vector semantics diverge from the scalar model.
