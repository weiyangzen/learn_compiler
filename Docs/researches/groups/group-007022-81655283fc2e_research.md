## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-crypto-instructions.s`
- Purpose: auto-generated `llvm-mca` regression for C1 Nano’s AArch64 crypto scheduling model, checking instruction-table metadata and per-resource pressure for AES, SHA1/256/512, SHA3, SM3, and SM4 operations.
- Configuration: runs `llvm-mca -mtriple=aarch64 -mcpu=c1-nano -mattr=+sve-aes,+sha3,+sm4 -instruction-tables` on `../Inputs/crypto-instructions.s`, so feature gating is part of the contract.
- Important symbols: `C1NanoUnitVALU0/1` handle the lighter crypto/vector ops; `C1NanoUnitVMC` is the dominant unit for `sha512*`, `sm3*`, and `sm4*`. Latencies split into a fast tier (`3-4`) and a heavy tier (`9`), with heavy ops at `RThroughput 7.00`.
- Integration role: validates that the C1 Nano itinerary/scheduler tables in LLVM map crypto opcodes onto the expected functional units and expose no load/store/side-effect flags.
- Risks: assertions are fully generated and very specific, so any scheduler retune, resource rename, or instruction-definition change will cause broad churn; dependence on the unseen input file means only the checked output is authoritative here.
- Study notes: the standout behavior is the bottleneck on `VMC` (`91.00` pressure/iteration), while AES/SHA1/SHA256-class ops are modeled as balanced across `VALU0/1`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-flag-manipulation-instructions.s`
- Purpose: checks C1 Nano modeling for AArch64 flag/NZCV-manipulation instructions (`setf8`, `setf16`, `rmif`, `cfinv`, `axflag`, `xaflag`).
- Configuration: `llvm-mca -instruction-tables` reads `../Inputs/flag-manipulation-instructions.s`; the inline mnemonics in this file are documentary, not the stdin consumed by the RUN line.
- Important symbols: all listed instructions are marked `HasSideEffects (U)`, which is the key semantic distinction here; all pressure lands on `C1NanoUnitALU0/1`, split evenly.
- Integration role: protects the scheduler model for flag-producing/flag-transforming instructions and ensures they are not treated as ordinary pure ALU ops.
- Risks: coverage is narrow and table-driven; if side-effect marking or ALU resource accounting changes, this test will fail even when encoding/parsing still works.
- Study notes: `rmif` is modeled as the cheapest (`Latency 1`, `RThroughput 1.00`), while the others are slower or lower-throughput but still plain dual-ALU consumers.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-forwarding.s`
- Purpose: timeline-based forwarding test for specific dependency chains on C1 Nano, using multiple `LLVM-MCA-BEGIN/END` regions instead of instruction-table dumps.
- Configuration: runs `llvm-mca ... --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2 < %s`; this file itself is the benchmark input.
- Important symbols: code regions `adrp`, `simd_mac_mla`, `simd_mac_dot`, `simd_mac_long`, `simd_mac_mixed`, `simd_mac_mul_to_accum`, and `simd_mac_size_mismatch`; checked fields are total cycles, block throughput, and per-instruction timeline states.
- Dependencies/integration: exercises forwarding assumptions between address-generation and load (`adrp` -> `ldr`), within same-family SIMD accumulators, across mixed accumulator families, and across accumulator-size mismatches.
- Risks: timeline tests are brittle because even small scheduler or forwarding-model changes alter spacing/columns; this file verifies model behavior, not correctness of any algorithmic output.
- Study notes: same-family accumulator chains pipeline cleanly; mixed MAC families also overlap well; `mul -> mla` and especially element-width mismatches serialize much more aggressively (`805` cycles for the size-mismatch region), which is the main behavioral signal.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fp16fml-instructions.s`
- Purpose: auto-generated instruction-table regression for FP16 fused multiply-long variants (`fmlal`, `fmlal2`, `fmlsl`, `fmlsl2`) on C1 Nano.
- Configuration: RUN reads `../Inputs/fp16fml-instructions.s`; the visible extra line `-instructions.s | FileCheck %s` is a suspicious non-comment artifact in the test source.
- Important symbols: lane and full-vector forms are all modeled identically at `1` uOp, `Latency 4`, `RThroughput 0.50`, using only `C1NanoUnitVMAC0/1` with even split.
- Integration role: validates LLVM’s per-op scheduling/resource model for FEAT_FP16FML-style vector MAC instructions on this CPU target.
- Risks: the stray `-instructions.s | FileCheck %s` line looks malformed and could indicate a generation/editing artifact; assertions are otherwise very sensitive to VMAC mapping changes.
- Study notes: LLVM collapses all visible shape variants onto the same microarchitectural cost, so the scheduler distinguishes opcode class, not lane-selection form.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fptoint-instructions.s`
- Purpose: instruction-table regression for floating-point rounding-to-integer vector instructions (`frint32x/z`, `frint64x/z`) on C1 Nano.
- Configuration: RUN consumes `../Inputs/fptoint-instructions.s`; like the FP16FML file, this source also shows a stray `-instructions.s | FileCheck %s` artifact.
- Important symbols: all `2d`, `2s`, and `4s` forms are modeled the same: `1` uOp, `Latency 4`, `RThroughput 0.50`, pressure split across `C1NanoUnitVALU0/1`.
- Integration role: protects the cost model for vector FP-to-int rounding instructions, which matter for scheduling and machine-model analysis rather than functional lowering.
- Risks: malformed visible text suggests a generated-file glitch; the test only covers vector forms visible in the checks and does not document scalar behavior.
- Study notes: unlike MAC-heavy FP ops, these are plain vector-ALU consumers, not VMAC users.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-i8mm-instructions.s`
- Purpose: auto-generated regression for AArch64 integer 8-bit matrix/dot-product instructions under the C1 Nano scheduling model.
- Configuration: RUN reads `../Inputs/i8mm-instructions.s`; this file also contains the same suspicious stray `-instructions.s | FileCheck %s` line.
- Important symbols: `smmla`, `ummla`, `usmmla` use `C1NanoUnitVALU0/1`; `sudot`/`usdot` variants use `C1NanoUnitVMAC0/1`. All visible ops are `1` uOp, `Latency 4`, `RThroughput 0.50`.
- Integration role: checks that LLVM distinguishes matrix-multiply-class ops from dot-product-class ops in the microarchitecture model rather than flattening them onto one unit family.
- Risks: resource-class separation is the interesting part, so any backend retune will produce meaningful but noisy diffs; the stray text line again suggests test-generation cleanup issues.
- Study notes: this file is useful for spotting the model’s internal split between “MMLA-like” vector ALU execution and “DOT-like” VMAC execution.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-js-instructions.s`
- Purpose: minimal regression for the JavaScript conversion instruction `fjcvtzs` on C1 Nano.
- Configuration: RUN reads `../Inputs/js-instructions.s` with `-instruction-tables`.
- Important symbols: only one opcode is covered; it is modeled as `1` uOp, `Latency 4`, `RThroughput 1.00`, using `C1NanoUnitVALU0/1` equally.
- Integration role: acts as a smoke test that the FEAT_JSCVT instruction is recognized and mapped to a non-default scheduling profile for this CPU.
- Risks: extremely narrow coverage; a single-opcode file will not catch broader JS-conversion extension regressions beyond this mnemonic.
- Study notes: compared with many other vector/FP-style instructions in this subset, `fjcvtzs` has worse throughput (`1.00` reciprocal) despite using the same VALU pair.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mops-instructions.s`
- Purpose: exhaustive instruction-table regression for AArch64 MOPS copy/set instructions and their alias/writeback variants on C1 Nano.
- Configuration: RUN reads `../Inputs/mops-instructions.s`; the few visible instructions near the top are only illustrative, while the checks cover a much larger expanded opcode set including `cpyfp*`, `cpyfm*`, `cpyfe*`, `cpyp*`, `cpym*`, `cpye*`, `set*`, `setg*`, and `xzr` special cases.
- Important symbols: every instruction is `HasSideEffects (U)` and most are both load/store-like (`MayLoad`/`MayStore` for copy forms, store-only for `set*`). Pressure is concentrated on `C1NanoUnitALU0/1` plus `C1NanoUnitLdSt`; no `Ld1` use appears.
- Integration role: validates alias expansion and scheduler classification for FEAT_MOPS instructions, including timing differences between `p`, `m`, and `e` families and between ordinary vs tagged/global set forms.
- Risks: very brittle due to volume and specificity; small alias-name or cost-model adjustments will cause massive diffs. Because the source stdin is external, this file mainly documents expected output rather than the authoritative instruction list.
- Study notes: the model groups MOPS into three rough cost tiers: `cpyp`/`setp`/`setgp` are heaviest, `cpyfp` is intermediate, and `cpyfm`/`cpyfe`/`cpym`/`cpye`/`setm`/`sete`/`setgm`/`setge` are lightest.

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-mte-instructions.s`
- Purpose: auto-generated regression for AArch64 Memory Tagging Extension instructions on C1 Nano, spanning arithmetic/tag-generation, tagged loads/stores, pair stores, and granule operations.
- Configuration: RUN reads `../Inputs/mte-instructions.s` with `-instruction-tables`.
- Important symbols: arithmetic/tag ops (`irg`, `addg`, `subg`, `gmi`, `subp`, `subps`) use `ALU0/1`; tagged loads/stores use `LdSt`, with `ldg` split across `Ld1` and `LdSt`, and `ldgm` much heavier on both. Side-effect marking is significant for `irg`, `subg`, `subps`, writeback store forms, `ldgm`, `stgm`, and `stzgm`.
- Integration role: checks the scheduler/resource model for FEAT_MTE instructions, including SP/ZR operand forms and pre/post-indexed addressing variants.
- Risks: large generated surface means high churn if instruction properties or resource tables change; side-effect flags are central and easy to regress. The test verifies modeled costs, not tag semantics.
- Study notes: `irg` is the standout ALU-heavy op (`Latency 4`, `RThroughput 3.00`), `ldgm` is far more expensive than `ldg`, and `st2g`/`stz2g` are modeled as doubled `LdSt` consumers relative to `stg`/`stzg`.
