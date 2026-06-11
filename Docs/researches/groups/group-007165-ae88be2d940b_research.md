## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-gpr.s`
- Purpose: regression test that `llvm-mca` models Zen 3 integer register move elimination for GPR-to-GPR `mov` and `xchg`, in both 32-bit and 64-bit forms.
- Important configuration: `RUN` uses `llvm-mca -mcpu=znver3 -iterations=1000 -timeline -register-file-stats`; four `LLVM-MCA-BEGIN/END` regions isolate `movl`, `movq`, `xchgl`, and `xchgq` chains.
- Key expectations: plain `mov` is modeled as `1` uOp, latency `0`, throughput `0.17`, with `Zn3IntegerPRF` reporting `14000` optimizable moves and `14000` eliminated; `xchg` is modeled as `2` uOps, throughput `0.33`, yet still reports `28000` optimizable/eliminated moves, implying llvm-mca decomposes swaps into eliminable rename moves.
- Integration role: validates the Znver3 scheduler/register-file model plus generated `FileCheck` output shape, including zero register mappings and zero resource pressure for these rename-only cases.
- Risks/study notes: very brittle to timeline formatting and machine-model tuning; the `FIXME` about `MOVSX32rr32` shows this file is intentionally incomplete for related sign-extension move cases.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-mmx.s`
- Purpose: checks that MMX register-to-register `movq` on Znver3 is not rename-eliminated like XMM/GPR move chains.
- Important configuration: single-region test, `-iterations=100`, `-timeline`, `-register-file-stats`; eight instructions rotate values through `%mm0`..`%mm7`.
- Key expectations: each `movq %mmN, %mmM` is `1` uOp, latency `1`, throughput `0.25`; register-file stats show `800` mappings created and `66` max live mappings in `Zn3FpPRF`, with no move-elimination counters.
- Integration role: anchors legacy MMX behavior to FP physical-register allocation and FP pipe usage, with resource pressure spread across `Zn3FP0`..`Zn3FP3`.
- Risks/study notes: long scheduler waits (`31`-`37` cycles average) show dependency buildup; this file distinguishes MMX from modern SIMD rename elimination and would fail if MMX were ever remapped onto a different rename/elimination path.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-sse-xmm.s`
- Purpose: verifies full move elimination for XMM register-to-register copies across six SSE encodings: `movaps`, `movups`, `movapd`, `movupd`, `movdqa`, `movdqu`.
- Important configuration: six `LLVM-MCA` regions, each a 16-instruction ring over `%xmm0`..`%xmm15`; `RUN` uses `-iterations=1000 -timeline -register-file-stats`.
- Key expectations: every form is `1` uOp, latency `0`, throughput `0.17`; `Zn3FpPRF` shows `16000` optimizable moves and `16000` eliminated with zero mappings created and zero resource pressure.
- Integration role: guards that aligned vs unaligned and float vs integer mnemonic variants all hit the same rename-elimination path in the Znver3 model.
- Risks/study notes: this is a large generated oracle with duplicated checks, so harmless formatting/model changes will be noisy; only register forms are covered, so it does not say anything about load-folded or store forms.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/reg-move-elimination-x87.s`
- Purpose: proves `fxch` on the x87 stack is modeled as an executed, serialized instruction rather than a free rename.
- Important configuration: one `LLVM-MCA` region with `fxch %st(0)` through `fxch %st(7)` plus a final `fxch %st(0)`; `RUN` uses `-iterations=1000 -timeline -register-file-stats`.
- Key expectations: each `fxch` is `1` uOp, latency `1`, throughput `1.00`, and marked with side effects (`U`); total mappings created is `9000`, max live `100`, and resource pressure lands on all four integer ALUs rather than FP execution units.
- Integration role: locks down special x87-stack modeling, including non-elimination, queue buildup, and side-effect classification in llvm-mca output.
- Risks/study notes: the summary shows total mappings but zero mappings in the named FP/Integer PRFs, so x87 clearly uses separate internal accounting; that makes this test especially sensitive to how llvm-mca reports legacy register files.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-adx.s`
- Purpose: instruction-table test for Znver3 scheduling/resource modeling of ADX instructions `adcx` and `adox`, in 32/64-bit register and memory-source forms.
- Important configuration: `RUN` uses `llvm-mca ... -instruction-tables`; no timelines, only per-instruction latency/throughput/resource tables.
- Key expectations: all forms are `1` uOp; register forms have latency `1`, throughput `1.00`; memory forms have latency `5`, `MayLoad`, and add evenly distributed AGU/LSU/load pressure (`0.33` each across the three-way load path) while all forms consume all four ALUs.
- Integration role: checks the Znver3 machine model’s decomposition of ADX ops into integer execution plus optional load resources.
- Risks/study notes: this does not validate CF-vs-OF dependency behavior, only standalone instruction costs; any rebalance of symmetric ALU or load-port accounting will require bulk check regeneration.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-aes.s`
- Purpose: instruction-table coverage for AES-NI instructions on Znver3: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`.
- Important configuration: `RUN` uses `-instruction-tables`; each opcode appears in register-source and memory-source form, with `aeskeygenassist` using immediate `$22`.
- Key expectations: all forms are `1` uOp; register forms have latency `4`, throughput `0.50`; memory forms have latency `11`, `MayLoad`, and add `Zn3FP45` plus evenly split LSU/load pressure, while base compute pressure sits on `Zn3FP0` and `Zn3FP1`.
- Integration role: validates the Zen 3 AES scheduling model, especially that load-folded forms remain single-uOp in llvm-mca while carrying extra memory-resource cost.
- Risks/study notes: only scalar-XMM AES forms are covered; the immediate in `aeskeygenassist` is likely semantically irrelevant for timing here, so this is primarily a microarchitectural cost regression test rather than semantic coverage.
