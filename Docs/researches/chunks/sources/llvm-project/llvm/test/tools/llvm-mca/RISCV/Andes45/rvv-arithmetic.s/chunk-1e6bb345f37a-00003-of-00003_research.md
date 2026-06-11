## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-arithmetic.s`

This chunk is part of an LLVM `llvm-mca` regression test for RISC-V vector arithmetic scheduling/resource modeling on the Andes45 CPU model. The visible content is almost entirely `# CHECK-NEXT:` FileCheck expectations, paired with RISC-V vector setup instructions and arithmetic instructions.

Purpose: validate that `llvm-mca` reports expected resource pressure/usage for RVV arithmetic instructions under many `vsetvli` configurations. The repeated pattern is:

- `vsetvli t3, zero, <SEW>, <LMUL>, tu, mu`
- one RVV arithmetic instruction
- expected numeric resource usage, usually `1.00`, `2.00`, `4.00`, or `8.00`

Important visible instruction families:

- Widening subtract/add: `vwsub.vv`, `vwsub.vx`, `vwaddu.wv`, `vwaddu.wx`, `vwadd.wv`, `vwadd.wx`, `vwsubu.wv`, `vwsubu.wx`, `vwsub.wv`, `vwsub.wx`
- Averaging add/sub: `vaaddu.*`, `vaadd.*`, `vasubu.*`, `vasub.*`
- Carry/borrow mask ops: `vmadc.*`, `vmsbc.*`, including masked forms using `v0`
- Reverse subtract: `vrsub.vi`, `vrsub.vx`
- Saturating add/sub: `vsaddu.*`, `vsadd.*`, `vssubu.*`, `vssub.*`

Configuration coverage is the core of the test. The chunk repeatedly varies:

- SEW: `e8`, `e16`, `e32`, `e64`
- LMUL: fractional `mf8`, `mf4`, `mf2`, and integral `m1`, `m2`, `m4`, `m8`
- Tail/mask policy: consistently `tu, mu`
- Operand forms: vector-vector, vector-scalar, vector-immediate, and masked variants

Dependencies and integration role: this is not standalone executable logic; it depends on LLVM’s lit/FileCheck test harness and `llvm-mca` output format. It is coupled to the Andes45 scheduling/resource model and to stable formatting of `llvm-mca` resource-pressure tables. A change in RISC-V scheduling definitions, resource names/order, or `llvm-mca` formatting can require updating many adjacent check lines.

Risks: the file is highly repetitive and brittle. Small model changes can produce very large diffs. Because the chunk only shows expected output, not the `RUN:` lines or complete table header, the exact resource column represented by the repeated numeric slot cannot be identified from this excerpt alone. The visible checks also rely on exact instruction order via `CHECK-NEXT`, so inserting or removing even one tested variant will cascade failures.

Study notes: focus on the scaling pattern. Many non-widening arithmetic ops scale with LMUL as `m1 -> 1.00`, `m2 -> 2.00`, `m4 -> 4.00`, `m8 -> 8.00`, while fractional LMULs typically remain `1.00`. Widening operations often start doubling at lower effective widths, with `m1` commonly showing `2.00` and larger LMULs scaling upward. The test is useful as a map from RVV instruction class plus SEW/LMUL to Andes45 modeled resource usage.
