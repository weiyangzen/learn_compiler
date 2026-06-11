## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-1.s`
FileCheck regression for `llvm-mca -mcpu=btver2 -bottleneck-analysis -timeline` on a 4-instruction integer add cycle. It verifies loop-carried register dependencies across `%eax/%ebx/%ecx/%edx` dominate backend pressure (`94.04%`), with no resource bottleneck; the main risk is brittleness to critical-sequence formatting and dependency-probability changes.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-2.s`
Single-instruction bottleneck test for `vhaddps %xmm0, %xmm0, %xmm1` under `-iterations=100 -bottleneck-analysis`. The checks pin this to a pure resource-pressure case on `JFPA` and `JFPU0` with no data dependencies, so it guards BtVer2 FP pipe attribution more than generic timeline behavior.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-3.s`
Memory-copy-like load/store chain run with `-noalias=false` and bottleneck analysis. It proves the modeled bottleneck is loop-carried memory dependence plus `%xmm0` register reuse, not raw resource pressure, so it is an alias-sensitive regression for the memory-dependence engine and critical-sequence reporting.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-4.s`
Three-instruction dot-product-style reduction (`vmulps` then two `vhaddps`) with bottleneck reporting enabled. The important check is mixed causality: the first `vhaddps` is mostly blocked by `JFPA` interference while the second is blocked by the `%xmm3` RAW chain; this makes it a useful guard for combined resource and dependency hints.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-none.s`
Minimal summary-view test for one `add %eax, %ebx` with `-iterations 1 -bottleneck-analysis`. Its role is negative coverage: it requires the “No resource or data dependency bottlenecks discovered” message and implicitly rejects any backend-pressure section, so output wording changes are the main fragility.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-1.s`
Tests super-register clearing after `imulq $5, %rcx, %rax` is followed by `lzcnt %ecx, %eax`. The core point is that the 32-bit `lzcnt` kills the prior full `RAX` definition, allowing `and %rcx, %rax` to wait only on `lzcnt` and not the older `imul`; this guards rename/dependency modeling for upper-half clearing.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/clear-super-register-2.s`
Long-latency `vdivps %ymm0, %ymm1, %ymm3` is followed by `vaddps %xmm0, %xmm1, %xmm3` and many YMM adds. The visible intent is that the XMM write clears the upper half of `YMM3`, killing the divide result so later YMM consumers do not wait for the 38-cycle divide; throughput stays divide-limited, making this a precise rename/partial-register regression for vector regs.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/cmpxchg-read-advance.s`
Multi-region test using `# LLVM-MCA-BEGIN/END` to compare `cmpxchgq`, locked `cmpxchgq`, `cmpxchg8b`, and `cmpxchg16b` variants against nearby `imul` producers. It fixes uOps/latency/resource numbers and timeline behavior for these implicit-operand instructions, especially around lock cost and operand-read timing; risk is broad output sensitivity because eight regions must remain aligned.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-cmp.s`
Two-instruction test showing `cmp %eax, %eax` does not need the old `%eax` value to set flags before `cmovae`. The expected near-2 IPC and 1-cycle latencies make this a dependency-breaking flags regression rather than a resource test.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpeq.s`
Chain of `vpcmpeq*` self-compares that are treated as dependency-breaking. It verifies full parallelization at 2.00 IPC while still consuming normal vector resources, so it distinguishes “dependency-breaking” from “zero-uOp elimination.”

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-pcmpgt.s`
Similar structure to the previous file, but `vpcmpgt*` self-compares are modeled as zero idioms removed by the renamer. The key symbols are zero latency, zero resource pressure, and `DR`-only timeline entries, making this a strong regression for zero-idiom recognition.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-1.s`
Two `sbb reg, reg` instructions demonstrate that destination-value dependencies are broken but the EFLAGS chain still serializes execution. The test’s integration role is to keep llvm-mca from overestimating ILP for dependency-breaking idioms that still read/write flags.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependency-breaking-sbb-2.s`
`imul %edx, %eax`, `add %edx, %edx`, `sbb %eax, %eax` separates register and flag dependencies. The visible study point is that `sbb` does not wait on `%eax` from `imul`, but it does wait on EFLAGS from `add`, so the file guards partial dependency-breaking semantics.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dependent-pmuld-paddd.s`
Short vector-integer dependency chain: `vpmuldq` into two `vpaddd` consumers. It fixes BtVer2 latency/resource mapping across `JVIMUL`, `JVALU0`, and `JVALU1`, and the timeline shows queue growth from a tight RAW chain, so it is useful for studying vector integer pipeline balance.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/dot-product.s`
Baseline `vmulps` + `vhaddps` + `vhaddps` timing/resource test without bottleneck reporting. It overlaps with `bottleneck-hints-4.s` but here the role is the normal instruction-info/resource-pressure/timeline views for a scalar-reduction pattern.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-1.s`
Two-instruction test for `vhaddps (%rdi), %xmm1, %xmm2` after a `vshufps` producer. The important configuration is `-resource-pressure=false -timeline`; it pins the folded-load latency at 9 cycles and studies read-after-load scheduling for the XMM form.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/hadd-read-after-ld-2.s`
Same pattern as the prior file, but with YMM `vhaddps (%rdi), %ymm1, %ymm2`. The visible differences are 2 uOps and 2.00 reciprocal throughput, so it guards width-sensitive modeling of folded loads and vector pipe usage.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/independent-load-stores.s`
Ten independent memory RMW `addq $44, offset(%r14)` instructions are run both with default alias assumptions and with `-noalias=false`. This file’s integration role is to prove alias settings radically change throughput and queueing (about `1008` vs `6003` cycles), so it is a high-value regression for memory-disambiguation policy.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/instruction-info-view.s`
Output-format test for `-instruction-info=true/false` and default behavior. The code payload is the usual 3-FP-op sequence, but the real contract is whether the “Instruction Info” section appears or is suppressed; risk is entirely formatting-related.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-1.s`
Four isolated regions cover `vpinsrb`, `vpinsrw`, `vpinsrd`, and `vpinsrq` chains inserting integer values into XMM registers. All are expected to be 2-uOp, 7-latency operations with 1.00 IPC, so the file anchors BtVer2 integer-to-vector forwarding costs across element sizes.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-2.s`
Six single-instruction regions compare integer-to-FP conversions (`vcvtsi2s{s,d}`, legacy `cvtsi2s{s,d}`) against plain `movd/movq` into XMM. The study note is that conversions are modeled much slower (10-cycle latency, poor IPC) than raw moves (8-cycle latency, near-1 IPC), which makes this file useful when auditing transfer-path assumptions.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/int-to-fpu-forwarding-3.s`
Adds an explicit integer producer (`add %eax, %eax`) before two `vpinsrb` consumers. It checks that the insert instructions keep their 2-uOp/7-cycle cost while the overall block settles near 1 IPC, so this is a dependency-plus-forwarding integration test rather than a bare instruction-table check.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/load-store-alias.s`
Same 8-op load/store pattern as the memcpy-like tests, but explicitly run with `-noalias=false`. The file isolates the aliasing case and expects strong serialization in the timeline and wait stats, so it is the non-bottleneck-analysis counterpart to `bottleneck-hints-3.s`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/memcpy-like-test.s`
Memcpy-like sequence under default alias rules, expected to sustain almost 2 IPC. Its role is to keep the happy-path overlapping of independent loads and stores stable; comparing it to `load-store-alias.s` is the main study route.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/negative-read-advance.s`
One `add %ebx, %ebx` feeds five `vpinsrd` operations with different immediates and destination registers. This is a negative/regression case for read-advance heuristics: the inserts do not all become instantly ready, and later ones still accrue queue wait, which guards against overly aggressive operand-read modeling.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/one-idioms.s`
Large collection of `pcmpeq*` and `vpcmpeq*` self-compares described as dependency-breaking one-idioms. Unlike zero idioms they still consume vector resources and allocate FP register mappings; the visible `FIXME` notes llvm-mca handling is imperfect, so this file is both documentation and a brittle behavioral pin.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-2.s`
`imulq %rax, %rbx`, `lzcntw %ax, %bx`, `addl %ecx, %ebx` is a false-dependency test around partial writes to `BX/EBX/RBX`. The timeline proves the later full-width add waits behind the partial-register chain, so this protects BtVer2 partial-register hazard modeling.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-3.s`
`addw %cx, %dx`, `movw %ax, %dx`, `xorw %bx, %dx` forms a tight false-dependency chain on `%dx`. It is intentionally simple and shows ILP collapsing to 1 IPC even though the operations are individually cheap.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-4.s`
`imulw %ax, %bx` followed by `lzcntw %ax, %bx` and `addw %cx, %bx` demonstrates a false dependency on `%bx` that prevents the `lzcnt` from overlapping with the multiply. The key risk area is rename logic for 16-bit defs, not instruction-table data.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-5.s`
Single looping `lzcntw %ax, %bx` with a comment explicitly calling out a partial-register stall. It exists to pin the fact that a nominally cheap instruction can still behave like a throughput-limited chain because of false dependencies on the wider destination register.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-6.s`
`imul %edx, %ecx` then two memory `lzcntw` writes to `%cx` combine load folding with partial-register hazards. The visible study point is that the loads can start immediately, but the writes still serialize on `%ecx/%cx`, separating memory readiness from rename readiness.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-7.s`
`sete %r9b`, `movzbl %al, %eax`, shift, multiply, compare: a mixed-width integer chain. It studies how byte production, zero-extension, and later full-width arithmetic interact in the scheduler; the risk is subtle because the comments do not fully spell out the hazard, so the timeline is the main evidence.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update.s`
Classic partial-register case: `imulw %ax, %cx`, `addb %al, %cl`, then `addl %ecx, %ebx`. It demonstrates that a byte update to `CL` holds back a later 32-bit use of `ECX`, making it a concise baseline for this hazard class.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/pipes-fpu.s`
Cross-pipeline resource test covering VALU, VIMUL/STC, FPA/FPM, and XMM vs YMM forms. The important symbols are the specific resource names (`JFPA`, `JFPM`, `JFPU0/1`, `JSTC`, `JVIMUL`, `JVALU0/1`) and the very long `vsqrtps` latencies, so this file is effectively a BtVer2 vector-pipe map.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/pr37790.s`
Regression for PR37790 using `int3` plus `stmxcsr (%rsp)` with `-lqueue=2` and capped timeline cycles. It locks in side-effect and retirement behavior around a 100-cycle `int3`, with `stmxcsr` sitting behind it despite being a 1-cycle store; highly formatting-sensitive because the cycle cap is exact.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rank.s`
Dependency-graph ranking test over eight integer adds with multiple shared producers and consumers. The main value is the nontrivial chain structure: `%eax` fans out into `%ecx/%edx/%ebx`, then `%edx` and `%ebx` feed later ops, so it is useful for studying queue buildup and critical-node ordering.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/rcu-statistics.s`
Enables `-retire-stats` for one long `vsqrtps` followed by many `vaddps`. It verifies retire-control-unit histograms and ROB occupancy numbers under head-of-line blocking, so it integrates the retire model with normal scheduling rather than only checking execution resources.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-1.s`
`vaddps` produces `%xmm1`, then `vmulps (%rdi), %xmm1, %xmm2` uses a folded load operand. The comment and checks together show read-after-load behavior: the load side can be evaluated early enough that the multiply begins before the register input is fully available.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-2.s`
Two `imull` instructions, the second with a memory operand, test implicit-read read-advance behavior. The visible claim is that the memory multiply can start at cycle 2 because load evaluation precedes the implicit register reads; this is narrow but important for implicit-operand instructions.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-3.s`
Run with `-dispatch=3`, this mixes an integer add, a memory add to the same destination, and an independent add. It studies how read-advance interacts with wider dispatch and independent work; the notable risk is that small scheduler policy shifts can alter the queue timing without changing total cycles much.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-1.s`
`vxorps` zeroes `%xmm0`, `vmovaps` copies it to `%xmm1`, then `vaddps` consumes it. Register-file stats require all moves to be optimizable and eliminated in `JFpuPRF`, with no execution-resource usage for the zero idiom or move; this is a rename-stage regression first, timeline test second.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-2.s`
Legacy MMX/SSE move-elimination coverage: `pxor`, `movq`, `xorps`, and a chain of `mov*` forms. The checks show zero resource pressure and zero physical mappings despite many instructions, proving rename-stage elimination works across legacy encodings and move variants.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-3.s`
VEX-encoded version of the prior move-elimination theme using `vmovaps/vmovups/vmovapd/vmovupd/vmovdqa/vmovdqu`. It exists to keep vector move elimination consistent between legacy and VEX encodings and to ensure FP PRF stats stay at zero mappings.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-4.s`
Integer 32-bit move-elimination chain starting from `xorl %eax, %eax`. The important stats are all in `JIntegerPRF`: 12 optimizable moves, all eliminated, with no resource pressure, making this the scalar integer analogue of the FP move-elimination tests.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-5.s`
64-bit version of the previous scalar move-elimination test using `xorq` and `movq`. It guards that zero-idiom plus move-elimination behavior is preserved for full-width GPR moves, not just 32-bit zero-extending ones.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-6.s`
Mixed workload: `xor %rsi,%rsi`, four dependent `addq %rcx,%rcx`, and a final `movl %esi,%ecx`. The last move should still be eliminated, but unlike the pure move tests this file also checks realistic integer PRF allocation growth (`800` mappings, max `12`) under surrounding arithmetic.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-1.s`
Two dependent FP ops (`vaddps`, `vmulps`) with `-dispatch-stats -register-file-stats`. This is the baseline PRF test: no dispatch stalls, 10 FP mappings, and ordinary queue growth from dependence; it is the control case for the next files.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-2.s`
Same code as `register-files-1.s`, but with `-register-file-size=5`. The purpose is to surface RAT stalls from FP register scarcity while keeping the same instruction mix, so it ties dispatch-stall accounting directly to configurable PRF size.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-3.s`
`idiv %eax` repeated twice under `-register-file-size=5`. It fixes long integer-divide latency/throughput, integer PRF mapping counts, and the expected RAT stall share from a small PRF; this is more about rename capacity than execution-unit contention.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-4.s`
Longer `idiv %eax` stream (`22` iterations) without shrinking the PRF. The interesting visible effect is near-saturation of `JIntegerPRF` (`63` max used of `64`) plus some RAT and scheduler stalls, so it studies natural pressure buildup rather than artificial size reduction.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-5.s`
Large YMM-heavy block headed by `vdivps` and then many `vaddps` results spread across `%ymm1`-`%ymm15`. It is the strongest FP PRF pressure test in the set: max used mappings hits `64`, RCU stalls appear, and wait times show deep queues behind the divide and wide destination fan-out.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-aes.s`
Instruction-table test for AES ops (`aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, `aeskeygenassist`) in register and memory forms under `-instruction-tables`. It anchors BtVer2 uOp counts, latencies, throughput, and per-resource usage for AES instructions; the biggest risk is target-model churn because every resource number is explicitly pinned.
