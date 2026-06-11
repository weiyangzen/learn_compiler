## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-arithmetic.s`

This chunk is part of an `llvm-mca` regression test for the RISC-V Andes45 scheduling model, focused on RVV arithmetic instructions. The visible content is almost entirely `FileCheck` expectations for instruction throughput, latency, resource usage, and per-instruction resource pressure.

Important visible symbols and configuration:

- Test target: Andes45 RISC-V vector model, via resource names such as `Andes45VALU`, `Andes45CSR`, `Andes45VDIV`, `Andes45VMAC`, `Andes45VLSU`, and related units.
- Vector setup instruction: repeated `vsetvli t3, zero, <SEW>, <LMUL>, tu, mu`.
- Vector arithmetic covered in this chunk includes carry/borrow, reverse subtract, saturating add/subtract, and widening add/subtract forms:
  - `vmadc.vx`, `vmadc.vxm`
  - `vmsbc.vv`, `vmsbc.vvm`, `vmsbc.vx`, `vmsbc.vxm`
  - `vrsub.vi`, `vrsub.vx`
  - `vsaddu.vi`, `vsaddu.vv`, `vsaddu.vx`
  - `vsadd.vi`, `vsadd.vv`, `vsadd.vx`
  - `vssubu.vv`, `vssubu.vx`
  - `vssub.vv`, `vssub.vx`
  - `vwaddu.wv`, `vwaddu.wx`, `vwadd.wv`, `vwadd.wx`
  - `vwsubu.wv`, `vwsubu.wx`, `vwsub.wv`, `vwsub.wx`
- FileCheck verifies repeated SEW/LMUL combinations including `e8`, `e16`, `e32`, `e64` and LMULs from fractional forms such as `mf8`, `mf4`, `mf2` through `m1`, `m2`, `m4`, `m8`.

Dependencies and integration role:

- Depends on LLVM lit/FileCheck test infrastructure and `llvm-mca` output formatting.
- Depends on the RISC-V backend recognizing the RVV instruction mnemonics and expanding `vsetvli` configuration correctly.
- Depends on the Andes45 scheduling/resource model assigning:
  - `vsetvli` to `Andes45CSR` with `1.00` resource pressure.
  - Most visible RVV arithmetic instructions to `Andes45VALU`.
  - LMUL-scaled pressure, commonly `1.00`, `2.00`, `4.00`, or `8.00`.
- The resource table establishes stable resource numbering for later pressure checks:
  - `[1]` is `Andes45CSR`.
  - `[8]` is `Andes45VALU`.
- The aggregate visible pressure reports `1120.00` on CSR and `3408.00` on VALU for the full iteration represented by the complete test output.

Risks and maintenance concerns:

- This is a highly brittle golden-output test. Any legitimate change to `llvm-mca` formatting, instruction naming, resource naming, latency, throughput, or resource pressure will require large synchronized updates.
- The repeated `CHECK-NEXT` structure makes ordering significant; inserting, removing, or reordering even one generated instruction can cascade failures.
- The chunk starts and ends mid-file, so the RUN lines, target attributes, and the actual assembly input are not visible here.
- Widening instructions visibly scale pressure differently from non-widening arithmetic: for example, some `m1` widening cases consume `2.00` VALU pressure where simple arithmetic often consumes `1.00`. That distinction is important when editing the Andes45 model.

Study notes:

- Treat each `vsetvli` plus following RVV instruction as a validation pair: CSR setup should cost one CSR unit, then the arithmetic instruction should consume VALU resources scaled by vector width/LMUL.
- The test is validating scheduler model behavior, not arithmetic correctness.
- Masked carry/borrow forms use `v0` explicitly, e.g. `vadc.vvm`, `vadc.vxm`, `vsbc.vvm`, `vsbc.vxm`.
- The visible pattern suggests the test is generated or mechanically structured; manual edits should preserve alignment, instruction order, and exact `CHECK-NEXT` sequencing.
