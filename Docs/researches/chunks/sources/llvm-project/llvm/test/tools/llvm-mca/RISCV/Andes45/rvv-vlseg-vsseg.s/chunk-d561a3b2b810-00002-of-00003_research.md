## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/rvv-vlseg-vsseg.s`

This visible chunk is a large `llvm-mca`/FileCheck regression expectation for RISC-V RVV segment load/store instructions on the Andes45 scheduling model. It mainly records expected instruction metadata, resource names, aggregate resource pressure, and per-instruction resource pressure.

Important visible symbols and configuration:

- Processor resources listed: `Andes45ALU`, `Andes45CSR`, `Andes45FDIV`, `Andes45FMAC`, `Andes45FMISC`, `Andes45FMV`, `Andes45LSU`, `Andes45MDU`, `Andes45VALU`, `Andes45VDIV`, `Andes45VFDIV`, `Andes45VFMIS`, `Andes45VLSU`, `Andes45VMAC`, `Andes45VMASK`, `Andes45VPERMUT`.
- `VSETVLI` is expected to consume `Andes45CSR` with `1.00` resource pressure.
- RVV segment memory operations are expected to consume `Andes45VLSU`; visible aggregate pressure is `62886.00` on resource `[12]`, with `770.00` on CSR.
- Covered instruction families in the visible chunk include normal segment loads/stores, strided segment loads/stores, fault-first segment loads, indexed unordered/ordered loads, and indexed stores: `vlseg*`, `vsseg*`, `vlsseg*`, `vssseg*`, `vlseg*ff`, `vluxseg*`, `vloxseg*`, `vsuxseg*`, plus visible `vsoxseg*`.
- Element widths and LMUL settings vary through `e8/e16/e32/e64` and `mf8/mf4/mf2/m1/m2/m4`, expressed through repeated `vsetvli zero, zero, ..., tu, mu`.

Dependencies and integration role:

- This is test-source assembly plus FileCheck directives, depending on LLVM’s RISC-V assembler/disassembler naming, `llvm-mca` output formatting, and the Andes45 scheduling/resource model.
- It integrates as a regression test for binary-tooling behavior rather than program semantics: the key contract is that `llvm-mca` reports stable Andes45 resource usage for RVV segment memory instructions.
- The test also indirectly validates that instruction spellings such as `vsuxseg5ei32.v v8, (a0), v16` are accepted and reported consistently.

Risks and maintenance notes:

- The test is highly brittle: almost every line uses `CHECK-NEXT`, so harmless output formatting changes, resource renumbering, or scheduling model tuning will require broad updates.
- Very large expected values such as `Andes45VLSU[512]`, `515.00`, and aggregate `62886.00` suggest generated or formula-driven expectations; manual edits are error-prone.
- Some indexed forms show non-power-of-two increments at larger LMULs, for example `257.00`, `515.00`, `129.00`, and `65.00`; these are important to preserve if they reflect Andes45-specific indexed-memory overhead.
- The chunk starts and ends mid-file, so the visible text does not show the `RUN:` line, target options, full assembly input, or final FileCheck block closure.

Study notes:

- Read the file as an expected-output specification for Andes45 RVV memory scheduling.
- The recurring pattern is: configure vector type with `vsetvli`, then check the matching segment memory instruction’s resource pressure.
- Plain contiguous `vlseg/vsseg` pressure tracks segment count and LMUL more directly, while strided/indexed forms have much larger pressures and occasional extra units at wider LMULs.
- For changes to Andes45 RVV scheduling, update this test only after confirming whether the model or the expected generated table is the source of truth.
