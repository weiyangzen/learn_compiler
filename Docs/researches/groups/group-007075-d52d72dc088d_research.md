## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlxe-vsxe.s`
- Purpose: input corpus for RVV indexed load/store instructions, covering unordered (`vluxei*`, `vsuxei*`) and ordered (`vloxei*`, `vsoxei*`) forms.
- Important configuration: every instruction is preceded by `vsetvli zero, zero, e{8,16,32,64}, m{f8..m8}, ta, ma`, so the file sweeps EEW and LMUL combinations explicitly. All operations use base `(a0)`, destination/source `v8`, and index vector `v0`.
- Dependencies: requires RVV assembler support and whatever llvm-mca test imports this file to enable vector parsing; no standalone `RUN:` line exists here.
- Integration role: this is an `Inputs/` fixture, likely reused by higher-level RISCV llvm-mca tests to stress parsing/scheduling tables across many legal vector indexed memory variants.
- Risks: it validates breadth more than semantics; there are no embedded `CHECK:` expectations, and no masked forms or alternative registers, so coverage gaps would need to be caught by the consumer test.
- Study notes: the legal LMUL set narrows as EEW grows, which is useful for understanding RVV operand-encoding constraints reflected by the test matrix.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/zvbc.s`
- Purpose: minimal RVV `Zvbc` input file for vector carry-less multiply instructions.
- Important symbols/configuration: comment states these instructions “only work with EEW=64”; all blocks use `vsetvli ... e64` with LMUL `m1/m2/m4/m8`. Covered ops are `vclmul.{vv,vx}` and `vclmulh.{vv,vx}`.
- Dependencies: requires vector crypto bit-manip extension support plus RVV; intended for inclusion by another test rather than direct execution.
- Integration role: provides a compact operand matrix for verifying llvm-mca/assembler acceptance of `Zvbc` instructions at supported vector widths.
- Risks: only `.vv` and `.vx` forms are exercised; no masking or alternative tail/mask policies beyond `tu, mu`.
- Study notes: the `m8` block switches to `v8/v12/v24`, which avoids illegal overlapping wide-register groupings and is worth noting when reading RVV test style.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zba.s`
- Purpose: input list for scalar `Zba` address-generation/shift-add instructions.
- Important symbols/configuration: covers `add.uw`, `slli.uw`, `sh{1,2,3}add.uw`, and plain `sh{1,2,3}add`, all using `a0`.
- Dependencies: requires `Zba` extension support in the consuming test.
- Integration role: acts as a fixture for llvm-mca or parser tests that want a representative `Zba` opcode set without embedded assertions.
- Risks: purely syntactic corpus; no timing/resource expectations and no variation in registers/immediates.
- Study notes: this file is a good quick inventory of the scalar `Zba` opcodes llvm-mca is expected to recognize.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbb.s`
- Purpose: input corpus for scalar `Zbb` bit-manipulation instructions.
- Important symbols/configuration: spans boolean ops (`andn/orn/xnor`), bit counting (`clz/ctz/cpop` and `w` forms), min/max, sign/zero extension, rotates including immediates, `orc.b`, and `rev8`.
- Dependencies: requires `Zbb` enablement in the parent test.
- Integration role: reusable source set for parser/scheduler coverage of a broad `Zbb` subset.
- Risks: not exhaustive for all `Zbb` encodings, and absence of `CHECK:` lines means regressions depend on the upstream consumer.
- Study notes: pairing base and `w`-suffixed forms makes this useful for distinguishing RV64 word-operation handling.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbc.s`
- Purpose: tiny input file for scalar `Zbc` carry-less multiply instructions.
- Important symbols/configuration: includes exactly `clmul`, `clmulr`, and `clmulh`.
- Dependencies: requires `Zbc` support.
- Integration role: fixture-level opcode presence test for llvm-mca/assembler consumers.
- Risks: too small to catch operand-shape or scheduling corner cases; it only proves the three mnemonics parse in this operand form.
- Study notes: useful as the scalar analogue of the vector `Zvbc` input file.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbs.s`
- Purpose: input corpus for `Zbs` single-bit set/clear/invert/extract instructions.
- Important symbols/configuration: includes register and immediate forms for `bclr`, `bext`, `binv`, and `bset`.
- Dependencies: requires `Zbs` extension support in the consumer.
- Integration role: compact fixture covering the core opcode family and immediate/register encoding split.
- Risks: immediates are fixed to `1`, so edge-bit positions are not exercised here.
- Study notes: the file is a clean mnemonic map for `Zbs`; the immediate variants are especially relevant for encoding-table testing.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfh.s`
- Purpose: input file for `Zfh` half-precision floating-point computational, compare, and classify instructions.
- Important symbols/configuration: covers arithmetic (`fadd.h` through fused multiply-add variants), comparisons (`feq.h/flt.h/fle.h`), and `fclass.h`.
- Dependencies: requires half-precision FP support in the consuming test.
- Integration role: reusable fixture for llvm-mca instruction support across the major `Zfh` computational groups.
- Risks: no load/store or conversion ops here; those are separated into `zfhmin.s`, so consumers need both files for broader coverage.
- Study notes: register naming intentionally mixes ABI names (`fa*`, `fs*`, `ft*`), which helps confirm assembler alias handling.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfhmin.s`
- Purpose: input file for `Zfhmin`, focused on half-precision memory access, moves, and conversions.
- Important symbols/configuration: includes `flh/fsh`, raw moves `fmv.x.h` and `fmv.h.x`, and conversions between `h`, `s`, and `d`, with both default and explicit rounding (`rup`) examples.
- Dependencies: requires `Zfhmin` support and FP register parsing.
- Integration role: complements `zfh.s` by covering the minimal half-precision extension’s non-arithmetic surface area.
- Risks: conversion coverage is selective and asymmetric; there are no integer conversion ops or negative immediates/offsets.
- Study notes: explicit rounding-mode variants are the most ABI/tooling-relevant part here because they validate optional operand parsing.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zicond.s`
- Purpose: input file for `Zicond` conditional-zero instructions.
- Important symbols/configuration: contains `czero.eqz` and `czero.nez`, duplicated twice.
- Dependencies: requires `Zicond` enablement.
- Integration role: likely a minimal fixture for llvm-mca or parser handling of the extension’s small opcode surface.
- Risks: the duplicate pair suggests intentional repetition for throughput-style consumers, but with no comments or checks that intent is implicit only.
- Study notes: because the extension is tiny, this file is effectively a complete mnemonic inventory of what is visible in the prompt.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/MIPS/p8700.s`
- Purpose: standalone llvm-mca regression for the `mips-p8700` scheduling model under a `riscv64` triple, validating mixed integer, FP, memory, ALU, and control-transfer behavior.
- Important configuration: `RUN:` uses `llvm-mca -mtriple=riscv64 -mcpu=mips-p8700 -timeline -iterations=1`; `CHECK:` asserts 10 instructions, 17 cycles, 7.0 block throughput, and resource mapping across units such as `p8700GpDiv`, `p8700GpMul`, `p8700IssueLSU`, and `p8700IssueCTI`.
- Dependencies: depends on llvm-mca’s RISCV frontend, the `mips-p8700` CPU model, and FileCheck. Assertions are autogenerated by `utils/update_mca_test_checks.py`.
- Integration role: verifies that the machine model exposes the expected per-instruction latency/resource pressure and timeline behavior, not just instruction parsing.
- Risks: comments say the post-`jal` `add` “won't execute,” but llvm-mca still models the static block and the checks expect that instruction in totals; readers should not confuse simulation with real control-flow execution.
- Study notes: this file is a good example of how llvm-mca tests encode both headline metrics and per-instruction resource pressure tables for a custom CPU model.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/div-fdiv.s`
- Purpose: regression test for long-latency scalar divide pipelines on `sifive-u74`.
- Important configuration: `RUN:` uses `-mcpu=sifive-u74 -timeline -iterations=1`; body has only `div` and `fdiv.s`. Checks assert 67 total cycles, block throughput 65.0, and resource use of `VLEN512SiFive7IDiv` for `div` and `VLEN512SiFive7FDiv` for `fdiv.s`.
- Dependencies: llvm-mca SiFive7 scheduling data and FileCheck.
- Integration role: isolates divide-unit modeling so schedule-table regressions are obvious and not hidden by other instructions.
- Risks: only one integer and one FP divide form are tested; no dependency chain or overlap case is exercised beyond sequential issue.
- Study notes: the timeline shows the FP divide starting much later, making this a useful reference for serialized long-latency resource occupation in llvm-mca output.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass-c.s`
- Purpose: validates compressed-instruction GPR bypass behavior on `sifive-u74` with `+c`.
- Important configuration: `RUN:` adds `-mattr=+c -timeline -timeline-max-cycles=1000`; source uses only compressed mnemonics, while `CHECK:` expects canonical decompressed forms like `lui`, `add`, `addi`, `beqz`, `jr`. All visible latencies are 3 cycles, with alternating pressure on `PipeA` and `PipeB`.
- Dependencies: compressed-instruction decoding, SiFive7 scheduling model, FileCheck.
- Integration role: ensures compressed encodings inherit the expected scheduling/bypass data once lowered to internal opcodes.
- Risks: the test checks steady latency/resource assignment but does not expose explicit hazard penalties; all average wait times are zero.
- Study notes: this is valuable for understanding llvm-mca’s presentation layer, where compressed assembly often prints back as canonical scalar instructions in the report.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/gpr-bypass.s`
- Purpose: broad scalar bypass/scheduling regression on `sifive-u74`, including base integer ops, branches, loads, and `Zba`/`Zbb`.
- Important configuration: `RUN:` enables `-mattr=+zba,+zbb`; the block contains 91 instructions and checks 109 cycles, 45.5 block throughput, plus full per-instruction latency/resource tables. Notable canonicalization appears in checks: `sltiu a0, a0, 1` is reported as `seqz a0, a0`.
- Dependencies: SiFive7 machine model, `Zba`/`Zbb` instruction support, FileCheck.
- Integration role: acts as a large integration test for scalar scheduling-table completeness and operand bypass consistency across many opcode classes, including load-to-use style sequences.
- Risks: because everything is asserted in one monolithic test, benign formatting or scheduling-table changes can create a large update surface; it is also harder to localize failures quickly.
- Study notes: the alternating `PipeA`/`PipeB` usage and inserted dependent instructions after `mul`, `cpop`, and loads make this a useful map of modeled bypass latency expectations.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/instruction-tables-tests.s`
- Purpose: exhaustive format regression for llvm-mca `-instruction-tables` output modes on `sifive-u74` with vectors enabled.
- Important configuration: many `RUN:` lines sweep `-instruction-tables` values `normal`, `none`, and `full`, optionally combined with `-show-barriers` and `-show-encoding`. The body is only `vsetvli ... // Comment` and `vlm.v`, while checks validate column layouts, resource listings, opcode names (`VSETVLI`, `VLM_V`), bypass/resource annotations, encoding bytes, and the presence or absence of barrier columns.
- Dependencies: llvm-mca formatting logic, RISCV vector scheduling data, FileCheck prefix selection.
- Integration role: this is a presentation-contract test, ensuring CLI flags alter output structure exactly as intended while leaving core performance numbers stable.
- Risks: highly brittle to output formatting changes; even column or label renames will force widespread check churn. It also mixes semantic checks with formatting checks, so failures may be noisy.
- Study notes: this file is the clearest visible reference for how llvm-mca’s “normal” versus “full” instruction table modes differ, especially around resources, LLVM opcode names, and encoding display.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/jump.s`
- Purpose: control-transfer scheduling regression for direct jump, `jal`, `jalr`, and `ret` on `sifive-u74`.
- Important configuration: `RUN:` uses `-timeline -iterations=1`; checks expect 5 instructions, 200 total cycles, 5.0 throughput, and all pressure on `VLEN512SiFive7PipeB`.
- Dependencies: SiFive7 scheduling model and FileCheck.
- Integration role: verifies jump-family instructions are recognized and assigned the expected latency/resource characteristics.
- Risks: the timeline is truncated due to cycle limit, so only the first line is shown; this means the test is stronger on summary tables than on full visual schedule evolution.
- Study notes: the very high total-cycle count relative to instruction count stands out; whatever causes it is encoded in the model, and this test exists to pin that behavior.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/mask.s`
- Purpose: instruction-table regression for vector mask-producing and mask-consuming operations on `sifive-x280`.
- Important configuration: `RUN:` uses `-mcpu=sifive-x280 -iterations=1 -instruction-tables=full`; the body sets `e32,m1` then exercises integer mask compares, FP mask compares, `vmadc/vmsbc`, `vfirst.m`, `vpopc.m` (printed as `vcpop.m` in checks), `viota.m`, and prefix/suffix mask ops `vmsbf/m/sif/msof`.
- Dependencies: vector instruction support, SiFive scheduling/resource tables exposed under `sifive-x280`, FileCheck.
- Integration role: validates detailed per-opcode instruction-table metadata, especially LLVM opcode names and vector resource slices such as `VA1[1,3]` plus `VCQ`.
- Risks: this is single-configuration only (`e32,m1`), so behavior across other SEW/LMUL settings is not checked here.
- Study notes: the checks reveal opcode aliasing/canonicalization, for example `vmsgt*` and `vmsge*` source forms being reported as the underlying `vmslt*`/`vmsle*` style opcodes.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/scalar-load-store.s`
- Purpose: full instruction-table regression for scalar integer and floating-point loads/stores on `sifive-x280`.
- Important configuration: `RUN:` uses `-instruction-tables=full -iterations=1`; loads (`lh/flh/lw/flw/ld/fld`) check as 3-cycle, may-load ops, while stores (`sh/fsh/sw/fsw/sd/fsd`) check as 1-cycle, may-store ops. Output also pins LLVM opcode names like `C_LWSP`, `C_LDSP`, `C_FLDSP`, `C_SWSP`, `C_SDSP`, and `C_FSDSP`.
- Dependencies: llvm-mca instruction-table formatting, load/store scheduling data, FileCheck.
- Integration role: ensures both scalar memory timing and opcode-name canonicalization are stable, including compressed-opcode selection in the reported LLVM opcode column.
- Risks: the source mnemonics are uncompressed, but several check lines expect compressed internal opcode names; this is correct per current tables but could surprise maintainers.
- Study notes: this file is especially useful for seeing how llvm-mca separates displayed assembly syntax from underlying LLVM opcode naming.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/sp-bypass.s`
- Purpose: targeted regression for stack-pointer operand bypass handling on `sifive-u74`.
- Important configuration: `RUN:` uses `-timeline -iterations=1`; source mixes compressed and uncompressed SP-producing/consuming instructions. Checks show canonicalized forms (`c.mv` -> `mv`, `c.addi4spn`/`c.addi16sp` -> `addi`) with 3-cycle latency and 2.5 block throughput.
- Dependencies: compressed instruction decoding, SiFive7 scheduling model, FileCheck.
- Integration role: isolates SP-specific bypass logic, which is easy to mishandle because `sp` is both an ABI-special register and a common base/update operand.
- Risks: only a short straight-line dependency chain is tested; no memory ops or branch consumers of `sp` appear.
- Study notes: the zero average wait times and compact timeline make this a clean reference for expected SP dependency propagation through canonicalized compressed instructions.
