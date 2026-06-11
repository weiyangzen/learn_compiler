## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-sve-instructions.s`

This chunk is a `llvm-mca` regression oracle for AArch64 Neoverse V1 SVE behavior. The visible content is almost entirely `# CHECK-NEXT:` expectations that pin per-instruction scheduling/resource data for a large sweep of SVE instructions, so the file’s purpose here is not algorithmic logic but stability-testing of the machine model and output formatting.

Important visible symbols/configuration:
- `# CHECK-NEXT:` drives strict line-by-line `FileCheck` matching, making output order part of the contract.
- Instruction coverage is broad and systematic: predicate compares/logicals (`cmpne`, `eor`, `orr`, `nand`, `nors`), scalar/vector count and increment/decrement families (`cnt*`, `inc*`, `dec*`, `sqinc*`, `sqdec*`), FP/vector math (`fadd`, `fdiv`, `fcmla`, `fmaxnmv`, `frsqrte`, `scvtf`), load families (`ld1*`, `ldff1*`, `ldnf1*`, `ldnt1*`, `ld2*`, `ld3*`, `ld4*`), prefetches (`prfb/prfd/prfh/prfw`, `prfm`), predicate-state ops (`ptrue`, `ptrues`, `ptest`, `rdffr`, `setffr`), and system-register accesses (`mrs/msr` on `ZCR_EL*`, `ID_AA64ZFR0_EL1`).
- The numeric columns are the tested ABI/tooling-relevant payload: they encode expected latency / throughput / resource usage for Neoverse V1, so small numeric changes are semantically significant test changes.

Dependencies and integration role:
- Depends on `llvm-mca` textual output format, AArch64 SVE assembly parsing, and the Neoverse V1 scheduling model.
- Integrates as a target-specific backend regression test: if scheduling tables, resource mapping, or output layout changes, this file should fail and force deliberate review.

Risks:
- Extremely brittle to harmless-looking formatting or model tweaks because `CHECK-NEXT` requires exact ordering and exact numbers.
- The chunk is only a partial view, so command-line setup, RUN lines, and any surrounding section headers are not visible; interpretation should stay limited to “expected-output assertions for this target/model.”
- Coverage breadth increases maintenance cost: one backend change can invalidate many lines at once.

Study notes:
- Read this as a catalog of “instruction form -> expected Neoverse V1 performance signature.”
- Repeated variants are intentional: immediate vs register, predicated vs unpredicated, scalar-indexed vs vector-indexed addressing, sign/zero-extended addressing, and element width all appear to validate distinct scheduler/decoder paths.
- For backend work, the most informative clusters in this chunk are the memory families (`ld1*`/`ldff1*`), FP reductions (`faddv`, `fmaxv`, `fminv`), and saturating VL-scaled inc/dec instructions, because they expose nontrivial latency/resource differences rather than just “all 0.50/1.00” cases.
