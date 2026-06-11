## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vlseg-vsseg.s`

Partial view of a large LLVM `llvm-mca` regression test for RISC-V vector segmented load/store instructions on the `tt-ascalon-x` scheduling model. The visible chunk is dominated by `FileCheck` expectations for instruction info and resource pressure output.

Important visible symbols and configuration:
- `# CHECK-NEXT:` directives enforce exact consecutive `llvm-mca` output.
- Repeated `vsetvli zero, zero, e*, m*, tu, mu` establishes vector element width and LMUL before each tested instruction.
- Covered instruction families include segmented unit-stride, strided, fault-first, unordered indexed, and ordered indexed operations:
  - Loads: `vlseg*`, `vlsseg*`, `vlseg*ff`, `vluxseg*ei*`, `vloxseg*ei*`
  - Stores: `vsseg*`, `vssseg*`, `vsuxseg*ei*`, `vsoxseg*ei*`
- Segment counts visibly range from `2` through `8`; element/index widths include `e8`, `e16`, `e32`, and `e64`; LMUL variants include fractional and whole LMULs such as `mf8`, `mf4`, `mf2`, `m1`, `m2`, `m4`.
- Resource names checked include `AscalonLS`, `AscalonVA`, `AscalonVB`, plus scalar/floating resources `AscalonFPA`, `AscalonFPB`, `AscalonFXA/B/C/D`.

Dependencies and integration:
- Depends on LLVM’s lit/FileCheck testing style and `llvm-mca` textual output format.
- Exercises the RISC-V vector assembler syntax and the Ascalon-X processor scheduling/resource model.
- The resource table asserts that vector configuration uses `AscalonVA/VB`, while segmented memory operations consume `AscalonLS` resources. The visible aggregate pressure is `293.33` on each `AscalonLS` subresource and `385.00` on each vector pipe per iteration.

Risks:
- Extremely brittle: `CHECK-NEXT` ties the test to exact output order, spacing, resource names, and formatting.
- Large generated expectation blocks make semantic review difficult; a scheduling model change can require broad mechanical updates.
- The chunk starts mid-file, so RUN lines, target features, and full instruction input are not visible here.
- Because many instructions share repeated pressure values, copy/paste or generator mistakes could hide incorrect coverage unless the full source is audited.

Study notes:
- Read this as a scheduling-model conformance test, not handwritten assembly logic.
- The key pattern is: set vector type with `vsetvli`, issue one segmented memory op, then verify `llvm-mca` reports the expected instruction descriptor and resource pressure.
- Loads generally show `0.33` pressure on each `AscalonLS` subresource in the resource-pressure table; stores often show higher pressure for some unit-stride cases, while many indexed/strided store checks here still show `0.33`.
- The test is useful when changing RISC-V vector instruction itineraries, Ascalon resource definitions, or `llvm-mca` output formatting.
