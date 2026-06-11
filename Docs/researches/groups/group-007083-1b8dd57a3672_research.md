## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-avxvnni.s`
- Purpose/integration: llvm-mca regression for Alder Lake P AVX-VNNI instruction-table data, driven by `llvm-mca -mcpu=alderlake -instruction-tables | FileCheck`; it covers `{vex}` `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, and `vpdpwssds` in XMM/YMM register and memory-source forms, asserting 1 uOp / 5-cycle latency for register forms and 2 uOps / 13-cycle latency for memory forms, plus port usage concentrated on `ADLPPort00/01` with load pressure on `02/03/10`.
- Risks/study notes: the file is entirely scheduler-model validation, so failures usually mean Alder Lake itinerary/resource definitions changed rather than assembler semantics; notable pattern is identical modeled cost for XMM vs YMM here, and identical saturation vs non-saturation variants, which is worth checking if backend tables are later split by width or opcode.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi1.s`
- Purpose/integration: validates Alder Lake P modeling for BMI1 integer ops: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across 16/32/64-bit and load variants; `andn`/`bls*` are cheap 1-uOp register ops, `bextr` is modeled heavier at 2-3 uOps, and `tzcnt` is 1 uOp with 3-cycle latency plus load penalties.
- Risks/study notes: this test ties mnemonic aliases to canonical disassembly (`andnl`, `bextrl`, `tzcntw`, etc.), so churn can come from either asm printing or scheduler data; port pressure shows `bextr` is the main outlier using `ADLPPort00/01/06`, while most other ops are single-port-1 style with standard load-port additions.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-bmi2.s`
- Purpose/integration: checks BMI2 instruction-table entries for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`, with 32/64-bit register and memory-source forms; `mulx` is the most structurally complex case, while shifts/rotates are modeled as cheap 1-uOp register ops with 0.50 throughput.
- Risks/study notes: `mulxl` and `mulxq` are intentionally asymmetric in uOp/resource distribution, so backend changes to multiply lowering can break only one width; `pdep`/`pext` are modeled far cheaper than on some real CPUs, so this file should be read strictly as “LLVM’s Alder Lake schedule contract,” not a hardware-truth benchmark.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clflushopt.s`
- Purpose/integration: single-case llvm-mca check for `clflushopt (%rax)` on Alder Lake P, asserting `MayLoad`, `MayStore`, `HasSideEffects`, 3 uOps, 2-cycle latency, and broad multi-port pressure including store-related ports.
- Risks/study notes: because this is a side-effecting cache-management instruction, scheduler adjustments and memory-side-effect flags are the real regression target; any change in `MayStore`/`U` status is likely more significant than a small latency tweak.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-clwb.s`
- Purpose/integration: same style as `resources-clflushopt.s`, but for `clwb (%rax)`; it asserts 3 uOps, side effects, load/store flags, and the same broad port footprint with a longer modeled latency of 5 cycles.
- Risks/study notes: this file mainly guards that `clwb` remains distinct from `clflushopt` in latency while sharing the same resource class; if the backend merges them accidentally, this test should fail cleanly.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmov.s`
- Purpose/integration: exhaustive condition-matrix coverage for `cmovcc` in 16/32/64-bit forms with register and memory sources; all register forms are modeled as 1 uOp, 1-cycle latency, 0.50 throughput, while all memory forms become 2 uOps / 7-cycle latency with standard load-port additions.
- Risks/study notes: the main value is breadth rather than opcode complexity, ensuring every condition-code alias prints and schedules identically; if a single `cmovcc` variant diverges, it usually points to instruction-definition coverage gaps or printer inconsistencies, not execution-model nuance.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-cmpxchg.s`
- Purpose/integration: validates heavy atomic-like compare-exchange forms `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed spellings; all forms are marked `MayLoad` and `MayStore`, with very large uOp counts and wide port pressure, and `lock` does not change the modeled instruction-table numbers here.
- Risks/study notes: the equality between locked and unlocked modeled costs is itself a notable contract in this file; if backend modeling starts distinguishing bus-lock semantics or serialization more explicitly, this test will need coordinated updates.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-f16c.s`
- Purpose/integration: covers F16C conversion ops `vcvtph2ps` and `vcvtps2ph` for register/load/store variants and XMM/YMM widths; register forms are 2-uOp conversions, memory-source `vcvtph2ps` is faster-throughput than compute-only forms, and store forms add a third uOp plus store-port pressure.
- Risks/study notes: width changes affect latency (`xmm` vs `ymm`) but not resource class, so this file is useful when auditing vector-width-specific scheduling; immediate `$0` is fixed, so it does not probe rounding-control variant handling beyond baseline encoding.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fma.s`
- Purpose/integration: large matrix test for Alder Lake P FMA-family instruction tables, spanning `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*` over packed/scalar and XMM/YMM register plus memory-source forms; nearly all register forms are modeled as 1 uOp, 4-cycle latency, 0.50 throughput, with memory forms adding one load uOp and 11-12 cycle latency.
- Risks/study notes: this is primarily a consistency net across many opcode aliases and operand-order encodings (`132/213/231`), so localized failures often indicate missing schedule aliasing; notable simplification is that many semantically different FMA variants share identical resource footprints, which is intentional here but easy to regress when backend tables are refactored.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fsgsbase.s`
- Purpose/integration: checks `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32/64-bit forms, all marked `MayLoad`, `MayStore`, and `HasSideEffects`, with 1 uOp, extremely high 100-cycle latency, and low 0.25 throughput.
- Risks/study notes: these numbers are clearly modeling privileged/special-register access cost rather than ordinary ALU behavior; the test’s main sensitivity is side-effect and special-resource classification, not per-width differentiation, since every form is intentionally identical.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-gfni.s`
- Purpose/integration: validates GFNI instructions `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb` for register and memory-source forms; all register forms are 1 uOp, 5-cycle latency, 0.50 throughput, and memory forms add a load uOp with 12-cycle latency.
- Risks/study notes: the immediate-bearing affine forms and multiply form are intentionally modeled the same, so the file is guarding schedule alias reuse; if future backend work differentiates them, this test will force explicit justification.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lea.s`
- Purpose/integration: exhaustive addressing-mode sweep for `lea` over 16/32/64-bit destinations, multiple base/index/scale/displacement combinations, and three displacement classes (`0`, `-16`, `1024`); 32/64-bit forms are always 1 uOp / 1-cycle / 1.00 throughput, while 16-bit `leaw` is consistently modeled as 2 uOps / 2-cycle and consumes extra ports.
- Risks/study notes: this file is mainly about proving addressing complexity does not alter Alder Lake’s `lea` table entries in this subset, while operand size does; duplicated shapes like explicit scale `1` vs omitted scale help catch printer normalization and instruction-selection aliasing issues.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lzcnt.s`
- Purpose/integration: small test for `lzcntw/l/q` with register and memory-source operands; all register forms are 1 uOp, 3-cycle latency, 1.00 throughput, and memory forms add a load uOp and 8-cycle latency.
- Risks/study notes: it mirrors `popcnt` and `tzcnt` style checks, so unexpected divergence across these count instructions usually means schedule-table inconsistency; the resource model is simple and centered on `ADLPPort01` plus standard load ports.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-mmx.s`
- Purpose/integration: broad MMX instruction-table regression covering state-management (`emms`), moves, packs, arithmetic, logical ops, shifts, compares, multiply, unpack, and memory/store forms; the file captures a wide spread from zero-side-effect moves to side-effecting `emms` and MMX stores marked `U`.
- Risks/study notes: MMX is legacy and easy to neglect, so this file mainly guards schedule coverage and correct side-effect/store annotations rather than modern performance tuning; interesting outliers are `emms` with 10 uOps/`U`, store forms like `movd %mm0,(%rax)` marked side-effecting, and pack/unpack ops that heavily prefer `ADLPPort05`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-movbe.s`
- Purpose/integration: validates endian-swapping memory transfers `movbe` for 16/32/64-bit load and store forms; stores are heavier than loads, 64-bit store is the largest at 4 uOps, and port usage mixes load/store resources with compute ports due to byte-swap work.
- Risks/study notes: width materially changes both uOp count and throughput here, unlike plain `mov`; this makes the file a good check that backend lowering does not collapse `movbe` into generic memory-move modeling.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-pclmul.s`
- Purpose/integration: two-case test for `pclmulqdq` register and memory-source forms, asserting 1 uOp / 3-cycle / 1.00 throughput for register input and an added load uOp plus 10-cycle latency for memory input, with compute pressure isolated to `ADLPPort05`.
- Risks/study notes: the fixed immediate `$11` is only here to exercise encoding; the main contract is that carry-less multiply is modeled as a dedicated port-5 vector integer op, so backend resource reclassification would show up immediately.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-popcnt.s`
- Purpose/integration: checks `popcntw/l/q` register and memory forms; all register variants are 1 uOp, 3-cycle latency, 1.00 throughput, and memory-source forms add one load uOp with 8-cycle latency.
- Risks/study notes: the file intentionally matches the structural pattern of `lzcnt`; if one changes without the other after scheduler edits, that asymmetry deserves scrutiny because both are modeled as simple count ops on `ADLPPort01`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-prefetchw.s`
- Purpose/integration: validates `prefetch` and `prefetchw` as 1-uOp instructions with `MayLoad` and `MayStore`, 5-cycle latency, 0.33 throughput, and pure load-port resource pressure (`02/03/10`).
- Risks/study notes: unlike `prefetch` entries in some other files, these keep nonzero latency, so the distinction is part of the local test contract; because both forms are modeled identically, the file mostly guards opcode recognition and side-effect classification.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdrand.s`
- Purpose/integration: models `rdrandw/l/q` as very expensive side-effecting instructions with 25 uOps, 7.00 reciprocal throughput, and huge latency (`1386` for word, `100` for dword/qword), plus wide pressure across multiple core ports.
- Risks/study notes: the unusual word-form latency is the standout assertion and likely exists to preserve a backend-specific special case; since these are randomness instructions, this file is about preserving conservative modeling rather than matching ordinary execution heuristics.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-rdseed.s`
- Purpose/integration: same pattern as `rdrand`, but for `rdseedw/l/q`; it asserts 25 uOps, 7.00 throughput, side effects, and extreme latency (`1381` for word, `100` for dword/qword) with a slightly different port-pressure mix from `rdrand`.
- Risks/study notes: `rdseed` and `rdrand` being similar but not identical is the key contract; if a refactor deduplicates them too aggressively, this test should catch the loss of separate scheduler characterization.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse1.s`
- Purpose/integration: comprehensive SSE1/MMX-era instruction-table regression for arithmetic, logic, comparisons, scalar/vector converts, divides/square roots, moves, non-temporal stores, fences, MXCSR access, prefetches, and several MMX integer ops; it exercises register, memory, store, and side-effecting forms under a single Alder Lake P model.
- Risks/study notes: this file has many important outliers: zero-uOp register copies (`movaps`/`movups` reg-reg), very long-latency non-temporal stores (`movntps`/`movntq`), side-effecting `ldmxcsr`/`stmxcsr`/`sfence`, and mixed MMX/SSE conversion instructions with asymmetric 32/64-bit costs; it is a high-value canary for printer aliases, special flags, and schedule-table breadth, not just raw latency numbers.
