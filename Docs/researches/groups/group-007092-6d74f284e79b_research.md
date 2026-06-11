## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-bmi1.s`
- Purpose: regression test for `llvm-mca` BdVer2 scheduling/resource modeling of BMI1 instructions across register and memory forms.
- Important symbols/configuration: `RUN` fixes `-mtriple=x86_64-unknown-unknown -mcpu=bdver2 -instruction-tables`; `CHECK` asserts per-instruction `#uOps`, latency, reciprocal throughput, load/store flags, and resource pressure. Cases cover `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` in 16/32/64-bit forms.
- Dependencies/integration role: depends on stable `llvm-mca` table output and the BdVer2 processor model’s resource names (`PdEX0`, `PdEX1`, `PdLoad`, `PdAGLU01`). This is a target-specific regression test, not executable program logic.
- Risks: changes to instruction naming, output formatting, or BdVer2 scheduling data will break checks. `bextr`/`bls*`/`tzcnt` have materially different uOp counts and port usage from `andn`, so small itinerary edits can cascade.
- Study notes: register `andn` is modeled as 1 uOp, latency 1; most other BMI1 ops here are 2 uOps. Memory forms consistently add AGU/load pressure and push latency to 5 or 6. `tzcnt` is notable for using only `PdEX0` in the pressure table, unlike most of the other BMI1 ops that split across `PdEX0`/`PdEX1`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-clflushopt.s`
- Purpose: verifies BdVer2 modeling of `clflushopt`.
- Important symbols/configuration: single test case `clflushopt (%rax)`; `CHECK` expects 1 uOp, latency 5, throughput 1.00, both `MayLoad` and `MayStore`, plus `HasSideEffects (U)`.
- Dependencies/integration role: exercises `llvm-mca`’s handling of cache-management instructions that are not normal arithmetic or memory ops.
- Risks: side-effect classification and memory flags are easy places for regressions because this instruction behaves unlike plain loads/stores.
- Study notes: resource pressure is entirely on AGU/load-side resources (`PdAGLU01`, `PdLoad`) with no ALU execution-port pressure.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmov.s`
- Purpose: broad regression matrix for conditional-move instructions on BdVer2 across all conditions, widths, and register vs memory sources.
- Important symbols/configuration: covers 16 predicates for each of 16/32/64-bit `cmov*`; register-source forms are uniformly 1 uOp, latency 1, throughput 0.50. Memory-source forms are mostly 1 uOp with latency 5 and throughput 1.50, but some predicates (`be/a`, `l/ge/le/g`) are modeled as 2 uOps.
- Dependencies/integration role: validates that `llvm-mca` preserves per-condition scheduling differences instead of collapsing all `cmov` forms together.
- Risks: this file is sensitive both to formatting and to subtle condition-code itinerary splits. The asymmetry where some memory predicates take 2 uOps is easy to accidentally erase.
- Study notes: register forms always split evenly across `PdEX0`/`PdEX1` at `0.50` each. Memory forms add `PdAGLU01` and `PdLoad` pressure; the 2-uOp predicate subset also increases execution pressure to `1.50` on both `PdEX0` and `PdEX1`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmpxchg.s`
- Purpose: verifies heavy atomic compare-exchange forms on BdVer2.
- Important symbols/configuration: tests `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed forms. Expected costs are very high: 18/22 uOps and throughput 26.00/69.00.
- Dependencies/integration role: guards the scheduler model for rare but ABI-relevant atomic primitives used by runtimes and lock-free code.
- Risks: the `lock` forms are checked as identical to the unlocked forms in this output, so any future modeling distinction will require bulk check updates. Large uOp counts make this file sensitive to itinerary refactors.
- Study notes: despite being memory RMW instructions, the pressure table attributes everything to `PdEX1`; no separate AGU/load/store pressure is expected in this model output.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-f16c.s`
- Purpose: regression test for F16C conversion instructions on BdVer2, including scalar-width effects via XMM/YMM and memory/store variants.
- Important symbols/configuration: covers `vcvtph2ps` and `vcvtps2ph` with XMM/YMM sources and register/load/store destinations. Register conversions are 2 or 4 uOps; memory-load forms rise to 3 or 7 uOps; store forms remain 3 or 4 uOps with lower latency 4.
- Dependencies/integration role: validates interaction between floating-point convert resources (`PdFPCVT`) and vector execution resources.
- Risks: mixed load/store and XMM/YMM variants make this file sensitive to both decoder/uOp modeling and vector-width splits. `vcvtps2ph` store forms also exercise store-resource accounting.
- Study notes: all forms consume `PdFPCVT`. YMM `vcvtps2ph` adds `PdFPFMA` pressure, while load forms add AGU/load pressure and store forms add `PdStore`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma.s`
- Purpose: exhaustive BdVer2 regression suite for FMA3 instructions, covering `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, plus add-sub variants, across scalar/XMM/YMM and register/memory forms.
- Important symbols/configuration: all cases share the same `RUN` setup; register XMM forms are 1 uOp, YMM forms 2 uOps, memory forms add 5 cycles of latency and AGU/load pressure. The enormous `CHECK` matrix locks down output for mnemonic spelling, arity, and scheduling.
- Dependencies/integration role: acts as a comprehensive target-model baseline for fused FP multiply-add/subtract scheduling on BdVer2.
- Risks: extremely broad coverage means any formatting or itinerary change creates large churn. Because many mnemonics intentionally collapse to identical costs, accidental divergence or unintended deduplication would both be caught here.
- Study notes: pressure is dominated by `PdFPFMA` and `PdFPU0-3`, with memory forms adding `PdAGLU01` and `PdLoad`. Scalar and packed forms are modeled uniformly by family; width mainly changes uOp count, not throughput.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma4.s`
- Purpose: parallel regression coverage for AMD FMA4 encodings on BdVer2, including cases where either the first or second source is memory.
- Important symbols/configuration: tests `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, and add-sub forms with 4 operands. Register XMM forms are 1 uOp, YMM forms 2 uOps; both memory-position variants are checked separately and share the same modeled cost.
- Dependencies/integration role: validates legacy AMD-specific FMA4 scheduling distinct from the FMA3 file above, while still using the same `llvm-mca` table format.
- Risks: because FMA4 allows memory in multiple source positions, operand-order handling is a regression point. Any scheduler change that distinguishes memory operand position would fail many checks here.
- Study notes: like FMA3, pressure concentrates on `PdFPFMA` and `PdFPU0-3`; memory-source variants add AGU/load pressure but no special-store behavior. The model treats the two memory placements equivalently.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lea.s`
- Purpose: combinatorial test of `lea` scheduling on BdVer2 over displacement size, base/index choice, scale, and destination width.
- Important symbols/configuration: enumerates zero, `-16`, and `1024` displacements; base-only, index-only, base+index, and scaled addressing; destinations `%cx/%ecx/%rcx`. `leaw` is always 2 uOps and throughput 1.50; `leal`/`leaq` are 1 uOp and throughput 1.00, with latency increasing to 2 for scaled or more complex forms.
- Dependencies/integration role: protects target-specific address-generation modeling, especially the unusual difference between 16-bit and wider destinations.
- Risks: assembler pretty-printing canonicalizes some source spellings in the checks, so source-text changes may not match check text one-to-one. This file also assumes BdVer2 distinguishes simple vs complex `lea` latency.
- Study notes: all pressure is on `PdEX0`/`PdEX1`; no AGU/load pressure appears because `lea` computes addresses without memory access. Complexity primarily affects latency for 32/64-bit forms, not uOp count.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lwp.s`
- Purpose: verifies Llano/Bulldozer-era LWP instructions (`llwpcb`, `lwpins`, `lwpval`, `slwpcb`) in the BdVer2 model.
- Important symbols/configuration: every listed instruction is expected to be 1 uOp, latency 100, throughput 0.50, `MayLoad`, `MayStore`, and `HasSideEffects (U)`, regardless of register width or memory/register operand choice.
- Dependencies/integration role: covers obscure architectural instructions that still need consistent modeling and decoding support.
- Risks: these instructions are atypical and likely low-traffic; a scheduler cleanup could easily remove or normalize them incorrectly. The uniform “load+store+side effect” classification is particularly fragile.
- Study notes: despite the extreme latency, resource pressure is trivial and symmetric on `PdEX0`/`PdEX1`; the model appears to treat them as serialization-like side-effect ops rather than detailed memory pipelines.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lzcnt.s`
- Purpose: regression test for `lzcnt` forms on BdVer2.
- Important symbols/configuration: covers `lzcntw/l/q` in register and memory-source forms. All forms are 2 uOps with throughput 2.00; register latency is 2, memory latency is 6.
- Dependencies/integration role: validates bit-count instruction modeling distinct from `popcnt` and BMI1 `tzcnt`.
- Risks: `lzcnt`/`tzcnt`/`popcnt` are closely related semantically but modeled differently here; target-model consolidation could accidentally erase those differences.
- Study notes: pressure is concentrated on `PdEX0` only for compute, with memory forms adding AGU/load pressure. There is no `PdEX1` compute pressure in this file.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-mmx.s`
- Purpose: large regression suite for MMX instructions on BdVer2, spanning moves, packs, arithmetic, comparisons, shifts, unpacking, logic, stores, and `emms`.
- Important symbols/configuration: the `CHECK` table captures wide variation: `movd/movq` reg<->MMX conversions have long latency 11; most arithmetic/logical ops are 1 uOp with latency 2; multiply-like ops (`pmaddwd`, `pmulhw`, `pmullw`) are latency 4; memory forms usually add 5 cycles and load pressure. `emms` is side-effectful.
- Dependencies/integration role: exercises legacy SIMD/MMX scheduling and conversion paths that interact with integer, FP, and memory resources.
- Risks: this file is dense and heterogeneous; MMX support is legacy and easy to regress when refactoring vector itineraries. Side-effect modeling for `emms` and MMX-to-memory stores are especially easy to disturb.
- Study notes: resource usage is distributed across many FP/vector resources (`PdFPFMA`, `PdFPMAL`, `PdFPMMA`, `PdFPU*`, `PdFPXBR`) plus load/store resources. The pressure table is useful for understanding how BdVer2 maps MMX ops onto the floating-point/vector back end rather than integer ALUs.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-movbe.s`
- Purpose: verifies byte-swap move instruction modeling for 16/32/64-bit memory transfer forms.
- Important symbols/configuration: tests store and load variants of `movbe`. All forms are 1 uOp; stores have latency 1 and throughput 1.00, loads have latency 5 and throughput 1.50.
- Dependencies/integration role: covers endian-converting memory operations that combine load/store behavior with data manipulation.
- Risks: easy to regress if `movbe` is treated as either a plain move or a separate byte-swap sequence. Store/resource attribution must remain distinct from load forms.
- Study notes: store forms only use AGU plus `PdStore`; load forms use AGU, `PdLoad`, and both `PdEX0`/`PdEX1`, reflecting the extra byte-reordering work on load.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-pclmul.s`
- Purpose: regression test for carry-less multiply (`pclmulqdq`) on BdVer2.
- Important symbols/configuration: two forms only, register and memory-source. Register form is 5 uOps, latency 12, throughput 7.00; memory form is 6 uOps, latency 17, same throughput.
- Dependencies/integration role: validates crypto-relevant SIMD integer multiply modeling, likely used by codegen and performance analysis for GHASH-like kernels.
- Risks: high latency and specialized resource usage make this instruction sensitive to vector-multiply itinerary changes. The immediate operand `$11` is part of the canonical printed form and matters for check stability.
- Study notes: pressure lands heavily on `PdFPMMA` with a small `PdFPU0` component; memory form adds AGU/load pressure but not additional execution-port diversity.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-popcnt.s`
- Purpose: verifies `popcnt` scheduling on BdVer2 for 16/32/64-bit register and memory-source forms.
- Important symbols/configuration: all forms are 1 uOp, latency 4 for register and 8 for memory, throughput 2.00.
- Dependencies/integration role: complements the `lzcnt` and BMI1 count tests to pin down bit-manipulation instruction costs in the processor model.
- Risks: `popcnt` here differs sharply from `lzcnt` in both uOp count and resource split, so shared implementation changes can easily introduce silent regressions.
- Study notes: compute pressure is evenly split across `PdEX0` and `PdEX1`; memory forms add standard AGU/load pressure.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-prefetchw.s`
- Purpose: validates prefetch instruction modeling for `prefetch` and `prefetchw`.
- Important symbols/configuration: both instructions are checked as 1 uOp, latency 5, throughput 1.00, and marked as both `MayLoad` and `MayStore`.
- Dependencies/integration role: ensures non-binding memory-hint instructions still produce stable `llvm-mca` table output under BdVer2.
- Risks: `prefetch` classification is often model-specific; changes to side-effect or memory-flag treatment can break this file even if arithmetic scheduling is untouched.
- Study notes: all resource pressure is on AGU/load-side resources, with identical modeling for `prefetch` and `prefetchw` in this target.
