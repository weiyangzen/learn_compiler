## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/comparison.s`
- Purpose: assembly input corpus for RVV comparison/mask-producing ops, grouped by comment and exhaustively repeated across visible `SEW`/`LMUL` combinations.
- Important symbols/config: every case is prefixed by `vsetvli x28, x0, e{8|16|32|64}, {mf8..m8}, tu, mu`; comparison families covered are `vmseq*`, `vmsle*`, `vmsleu*`, `vmsne*`, `vmsgt*`, `vmsgtu*`, `vmslt*`, `vmsltu*` with `vv`, `vx`, and where defined `vi` forms.
- Dependencies/integration: depends on RVV assembler syntax plus integer regs `x28`/`x30` and vector regs `v8`; as an `llvm-mca` input file, it supplies instruction mix coverage rather than assertions or harness logic.
- Risks/study notes: coverage is hand-enumerated and easy to desynchronize across op families; immediate coverage uses only `12`, so encoding-range edge cases are not exercised here; omissions of some `SEW`/`LMUL` pairs appear intentional but are not documented in-file.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/conversion.s`
- Purpose: catalog of RVV widening, narrowing, sign/zero extension, and int/float conversion instructions for performance-model input.
- Important symbols/config: repeated `vsetvli` setup with `tu, mu`; covers `vsext`/`vzext` by factors `vf2`/`vf4`/`vf8`, scalar-vector FP conversions like `vfcvt.*`, narrowing `vfncvt.*`, and widening `vfwcvt.*`.
- Dependencies/integration: uses vector sources/dests `v8` and `v16`; depends on RVV plus vector floating-point support because many forms convert between integer and FP element types.
- Risks/study notes: this file is especially sensitive to legal width/LMUL pairing, so the missing combinations matter; only instruction presence/shape is visible, not expected latency/output; good study axis is to separate exact-width conversions from widening/narrowing conversions because register grouping changes.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fma.s`
- Purpose: input suite for integer, widening-integer, and widening-FP fused multiply/add-subtract families.
- Important symbols/config: `vmacc`/`vmadd`/`vnmsac`/`vnmsub` cover scalar and vector forms; widening integer MAC variants include `vwmacc*`; widening FP MAC variants include `vfwmacc`, `vfwmsac`, `vfwnmacc`, `vfwnmsac` with both `.vf` and `.vv`.
- Dependencies/integration: uses integer scalar regs `x8`/`x16`, FP reg `f16`, and vector groups `v8`, `v16`, `v24`; it is a dense opcode matrix intended to feed RVV scheduling/resource modeling.
- Risks/study notes: widening ops rely on distinct source/destination register groups, so copy/paste mistakes would be easy and hard to spot; no masking or policy variation beyond `tu, mu`; this is a good reference for the opcode naming pattern between accumulate/add/subtract and signedness.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/fp.s`
- Purpose: broad floating-point RVV opcode corpus spanning comparisons, arithmetic, classify/sign ops, fused ops, reciprocal/sqrt approximations, moves, and widening arithmetic.
- Important symbols/config: repeated `vsetvli x28, x0, e16|e32|e64, ...`; mixes scalar-FP (`ft0`, `f8`) and vector-vector forms; notable families include `vmf*` compares, `vfadd`/`vfsub`/`vfmul`/`vfdiv`, `vfclass`, `vfrec7`, `vfrsqrt7`, `vfsqrt`, `vfsgnj*`, `vfm*`/`vfnm*`, and widening `vfw*`.
- Dependencies/integration: requires RVV floating-point/vector support and exercises both scalar FP register interactions and vector-only FP ops, making it a central FP input file for `llvm-mca`.
- Risks/study notes: extremely repetitive manual coverage makes omissions or wrong scalar register classes plausible; approximation ops (`vfrec7`, `vfrsqrt7`) and move ops (`vfmv.*`) are included beside arithmetic, so this file is useful for checking whether the model distinguishes special FP datapaths.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mask.s`
- Purpose: input set for mask-register logical ops and mask-manipulation/counting instructions.
- Important symbols/config: logical mask families include `vmand`, `vmnand`, `vmandn`, `vmxor`, `vmor`, `vmnor`, `vmorn`, `vmxnor`; structural mask ops include `vmsbf.m`, `vmsif.m`, `vmsof.m`, `vid.v`, `vcpop.m`, `vfirst.m`.
- Dependencies/integration: depends on RVV mask semantics but still uses ordinary vector register names (`v7`, `v8`, `v9`, `v16`) plus scalar destination `x8`; the file contributes non-arithmetic mask-path coverage to the test inputs.
- Risks/study notes: using general vector register syntax for mask values can obscure that these are mask operations; `vfirst.m` coverage starts at `e16` in the visible file while others include `e8`, so coverage is not uniform; count/first-set ops are useful to distinguish scalar-result instructions from mask-to-mask transforms.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/minmax.s`
- Purpose: compact corpus for signed and unsigned vector min/max instructions.
- Important symbols/config: uses the standard `vsetvli ... tu, mu` pattern; covers `vmax`, `vmaxu`, `vmin`, `vminu` in `vv` and `vx` forms across the visible `SEW`/`LMUL` matrix.
- Dependencies/integration: relies only on integer/vector RVV syntax with scalar source `x30`; acts as a focused arithmetic input file rather than mixed-category coverage.
- Risks/study notes: there are no immediate forms here, so scalar-vs-immediate scheduling differences are out of scope; because all operand registers are reused (`v8`, `x30`), semantic diversity is low but opcode/encoding diversity is high.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mul-div.s`
- Purpose: integer multiply/divide/remainder input suite, including high-half, widening, and saturating multiply variants.
- Important symbols/config: covers `vmul`, `vdiv`, `vdivu`, `vrem`, `vremu`, `vmulh`, `vmulhu`, `vmulhsu`, widening multiplies `vwmul*`, and saturating `vsmul`; `vv` and `vx` forms are both present.
- Dependencies/integration: uses scalar `x30` and widening register groups `v8`/`v16`/`v24`; this file feeds integer ALU and long-latency divide/multiply paths into the `llvm-mca` RVV input set.
- Risks/study notes: widening and signedness combinations are the main correctness hazard in maintenance; only one scalar register and no masked forms are used, so the file isolates opcode-family coverage rather than operand-pressure realism.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/permutation.s`
- Purpose: broad RVV permutation/move/merge/shuffle corpus, including scalar/vector moves, gathers, slides, compress, and mask-driven merges.
- Important symbols/config: visible families include `vmv.*`, `vmv{1,2,4,8}r.v`, `viota.m`, `vcompress.vm`, `vslide*`, `vrgather*`, `vrgatherei16.vv`, integer `vmerge.*m`, FP `vfmerge.vfm`, and FP slide variants.
- Dependencies/integration: depends on mask register `v0`, integer scalars (`x8`, `x30`), FP scalar `ft0`, and multiple vector source groups (`v16`, `v24`); it likely exercises many cross-lane and special-move execution paths for `llvm-mca`.
- Risks/study notes: this file mixes pure moves, lane rearrangements, and mask-controlled selects, so it is easy to misclassify during study; immediate-based slide/gather coverage again uses only `12`; register-group move ops (`vmvNr.v`) are especially relevant for ABI/tooling work because they model whole-register transfers.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/reduction.s`
- Purpose: reduction-operation input suite for integer and floating-point reductions, including widening reductions.
- Important symbols/config: integer reductions include `vredand`, `vredor`, `vredxor`, `vredsum`, `vredmin*`, `vredmax*`; widening integer reductions include `vwredsum*`; FP reductions include `vfredmax`, `vfredmin`, `vfredosum`, `vfredusum`, `vfwredosum`, `vfwredusum`.
- Dependencies/integration: uses scalar seed/result lane convention through `.vs` forms with vector regs `v8`, `v16`, `v24`; contributes horizontal-operation coverage, which is distinct from the mostly lane-wise files above.
- Risks/study notes: reductions have different semantic structure from ordinary vector ops even though syntax stays simple; FP reductions begin only at `e16`, matching visible FP element support; because no masks appear, masked-reduction behavior is not covered here.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vle-vse-vlm.s`
- Purpose: unit-stride memory input suite covering basic vector loads/stores, mask loads/stores, and fault-only-first loads.
- Important symbols/config: unlike many arithmetic files, this one uses `vsetvli zero, zero, ..., ta, ma`; covers `vle{8,16,32,64}.v`, `vse{8,16,32,64}.v`, `vlm.v`, `vsm.v`, and `vle{8,16,32,64}ff.v`.
- Dependencies/integration: depends on base address register `a0`; the policy bits switch to tail/mask agnostic, which is notable for memory examples; it supplies baseline load/store opcode coverage for RVV memory-path modeling.
- Risks/study notes: the top comment has a visible typo (`unit-strde`); using `zero, zero` instead of a named temp register makes the file more purely declarative but may hide that `vl` is discarded; fault-only-first coverage is present only for loads, consistent with visible opcode set.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlse-vsse.s`
- Purpose: strided vector memory input suite for loads and stores.
- Important symbols/config: uses `vsetvli zero, zero, ..., ta, ma`; covers `vlse{8,16,32,64}.v` and `vsse{8,16,32,64}.v` with stride operand `t0`.
- Dependencies/integration: depends on base `a0` plus scalar stride `t0`; this isolates strided-memory forms from the unit-stride and segmented-memory files.
- Risks/study notes: coverage is intentionally narrow, with no fault-only-first or mask variants visible; because only one stride register is used and no negative/zero stride examples are present, operand-value corner cases are outside scope.

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlseg-vsseg.s`
- Purpose: the largest visible memory corpus, covering segmented, strided-segmented, indexed unordered/ordered segmented loads/stores, plus fault-only-first segmented loads.
- Important symbols/config: uses `vsetvli zero, zero, ..., tu, mu`; families include `vlsegN`/`vssegN`, `vlssegN`/`vsssegN`, fault-only-first `vlsegNe*ff`, indexed unordered `vluxsegN`/`vsuxsegN`, and indexed ordered `vloxsegN`/`vsoxsegN` for segment counts `2` through `8`.
- Dependencies/integration: depends on base `a0`, stride `a1`, and index vectors `v16`; this file is the main segmented-memory opcode matrix for the RVV `llvm-mca` inputs.
- Risks/study notes: manual enumeration is especially brittle because legality changes with both `NFIELDS` and `SEW/LMUL`; the visible omissions of higher `LMUL` at larger segment counts show the matrix is constrained, but the rationale is not documented in-file; this is the best file to study register-group pressure and memory-form taxonomy together.
