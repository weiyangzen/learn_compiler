## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-fp.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for RISC-V Andes45 RVV floating-point instructions. The visible content is almost entirely `FileCheck` expectations, not executable assembly bodies, and validates per-instruction resource pressure output across many `vsetvli` vector configurations.

Important visible symbols and instruction families:

- `vsetvli t3, zero, e{16,32,64}, m{f4,f2,1,2,4,8}, tu, mu` establishes RVV element width, LMUL, tail-undisturbed, and mask-undisturbed modes.
- Fused negative multiply/add/subtract families: `vfnmacc.vv`, `vfnmadd.vf`, `vfnmadd.vv`, `vfnmsac.vf`, `vfnmsac.vv`, `vfnmsub.vf`, `vfnmsub.vv`.
- Reciprocal/divide/sqrt estimate or expensive FP ops: `vfrdiv.vf`, `vfrec7.v`, `vfrsqrt7.v`, `vfsqrt.v`.
- FP sign operations and aliases/forms: `vfsgnjn.vf`, `vfneg.v`, `vfsgnj.vf`, `vfsgnj.vv`, `vfsgnjx.vf`, `vfabs.v`.
- Widening FP arithmetic: `vfwadd.{vf,vv,wf,wv}`, `vfwmul.{vf,vv}`, `vfwsub.{vf,vv,wf,wv}`.

Dependencies and integration role:

- Depends on LLVM’s test infrastructure and `FileCheck` syntax through `# CHECK-NEXT:` comments.
- Integrates with `llvm-mca` model validation for the Andes45 RISC-V scheduling/resources model.
- The numeric columns are expected resource-pressure values for each instruction. `vsetvli` consistently shows `1.00` in one resource column, while vector FP operations scale with LMUL or operation latency/resource usage.

Behavioral patterns visible:

- Many regular vector FP ops scale as `1.00`, `2.00`, `4.00`, `8.00` as LMUL increases.
- Some fractional LMUL cases still expect `1.00`, implying a minimum modeled resource cost.
- `vfrdiv.vf` has much higher costs, e.g. `22.00` for `e16`, `36.00` for `e32`, `64.00` for `e64`, scaling upward with LMUL.
- `vfsqrt.v` similarly has high costs, e.g. `20.00`, `34.00`, `62.00` base costs for wider element sizes.
- Widening ops often start at `1.00` for fractional LMUL but become `2.00` at `m1` and scale upward, reflecting widened destination/source grouping.

Risks:

- This file is brittle by design: any scheduling-model, formatting, resource-name/order, or `llvm-mca` output change can invalidate many `CHECK-NEXT` lines.
- The chunk begins mid-context, so the exact RUN lines, target attributes, resource header, and preceding assembly are unavailable.
- Repetitive expected-output blocks are easy to update incorrectly; a single missed vector mode or mismatched mnemonic would break the ordered check stream.

Study notes:

- Read each pair as “set vector type, then check expected resource pressure for one FP instruction.”
- Focus on the scaling rules: scalar setup cost for `vsetvli`, LMUL-driven scaling for most vector FP ops, and element-width-sensitive high costs for divide/sqrt.
- For debugging failures, first compare the resource column alignment and instruction spelling before assuming the cost model itself changed.
