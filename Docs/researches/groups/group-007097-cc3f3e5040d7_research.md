## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmov.s`
- Purpose: regression test for Broadwell `llvm-mca` modeling of `cmov` across 16 condition codes, three operand widths (`w/l/q`), and register-vs-memory sources.
- Important symbols/configuration: `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=broadwell -instruction-tables`; checks cover `#uOps`, latency, reciprocal throughput, load/store flags, and per-port pressure for `BWPort0/1/2/3/5/6`.
- Dependencies/integration: depends on `llvm-mca`, `FileCheck`, and Broadwell scheduling/resource tables; integrates as a generated golden test that validates both mnemonic normalization and microarchitectural accounting.
- Risks: `cmovbe*`/`cmova*` are modeled differently from most other conditions (extra uOp/latency), so backend rule changes can easily invalidate only those rows; memory forms also verify load-port usage and longer latency.
- Study notes: useful for learning how condition aliases collapse to the same backend pattern across widths, while memory variants consistently add load pressure on ports 2/3.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-cmpxchg.s`
- Purpose: checks Broadwell cost modeling for `cmpxchg8b/16b`, with and without explicit `lock`.
- Important symbols/configuration: only four instructions are tested; expected results are very heavy (`14`/`19` uOps, high latency, load+store flags set).
- Dependencies/integration: validates complex atomic read-modify-write instruction tables in `llvm-mca`; resource checks exercise nearly every execution/load/store-related port.
- Risks: `lock` forms are expected to match unlocked forms here, so any future distinction in modeling or printing would break this file; atomics are especially sensitive to scheduler-table tweaks.
- Study notes: this is a compact example of an instruction-table test for expensive microcoded operations rather than simple ALU/vector ops.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-f16c.s`
- Purpose: covers Broadwell F16C conversions: `vcvtph2ps` and `vcvtps2ph`, including XMM/YMM and register/load/store forms.
- Important symbols/configuration: checks show register forms as 2-uOp operations; memory-source forms add load cost; store-destination `vcvtps2ph` forms add store-port pressure.
- Dependencies/integration: depends on AVX/F16C instruction modeling inside Broadwell tables and on `llvm-mca` printing canonical AVX syntax with immediates.
- Risks: width-sensitive latency differences (`xmm` vs `ymm`) and store forms are easy places for regressions; immediate `$0` is part of the checked syntax.
- Study notes: good reference for how `llvm-mca` represents vector conversion instructions that are neither purely scalar nor full-width arithmetic.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fma.s`
- Purpose: exhaustive Broadwell FMA/FMSUB/FNMADD/FNMSUB coverage across operand orderings (`132/213/231`), data types (`pd/ps/sd/ss`), widths, and memory-source variants.
- Important symbols/configuration: all register forms are modeled as 1 uOp, latency 5, throughput 0.50; memory forms become 2 uOps with added load latency; resource pressure is concentrated on `BWPort0` and `BWPort1`, with memory forms also using ports 2/3.
- Dependencies/integration: validates the Broadwell FMA execution model and canonical instruction spelling produced by `llvm-mca`; heavily exercises generated FileCheck tables.
- Risks: because many mnemonics are expected to share identical metrics, any backend split by width/type/ordering will cause broad golden diffs; file size also makes failures noisy.
- Study notes: this file is effectively a matrix test proving that Broadwell treats a large family of FMA-class instructions uniformly except for memory-source penalties and YMM load-latency bumps.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-fsgsbase.s`
- Purpose: checks `rdfsbase/rdgsbase/wrfsbase/wrgsbase` in 32-bit and 64-bit destination/source forms.
- Important symbols/configuration: all forms are marked as having load+store effects and `U` side effects, with very high latency (`100`) and low throughput (`0.25`).
- Dependencies/integration: validates special-system-instruction modeling rather than normal integer execution; resource distribution is symmetric over ports 0/1/5/6.
- Risks: privilege-like/system-semantics instructions often change classification flags, so `MayLoad`, `MayStore`, or `HasSideEffects` changes would break this test even if performance numbers stay constant.
- Study notes: useful example of how LLVM models architecturally special instructions with conservative side-effect metadata.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lea.s`
- Purpose: broad combinatorial test for `lea` addressing forms over destination widths, base/index choices, scales, and displacements (`0`, `-16`, `1024`).
- Important symbols/configuration: every checked form is expected to be 1 uOp, latency 1, throughput 0.50, with pressure split between `BWPort1` and `BWPort5`.
- Dependencies/integration: verifies address-generation simplification and canonical printed syntax (`leaw/leal/leaq`) in Broadwell tables.
- Risks: this file assumes Broadwell does not distinguish “simple” versus “complex” LEA forms in this subset; if backend modeling starts differentiating scales/displacements, many lines will change.
- Study notes: helpful for seeing that these tests validate not just performance but also assembler normalization, since several textual inputs map to the same printed instruction form.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lzcnt.s`
- Purpose: tests `lzcnt` for `w/l/q` register and memory forms.
- Important symbols/configuration: register forms are 1 uOp, latency 3, throughput 1.00; memory forms are 2 uOps, latency 8, with load-port pressure on ports 2/3 and execution on port 1.
- Dependencies/integration: depends on BMI/LZCNT instruction scheduling in Broadwell and on correct mnemonic-width printing.
- Risks: easy to regress alongside `popcnt` because the expected metrics are structurally identical; memory penalties are part of the golden contract.
- Study notes: useful paired reading with `resources-popcnt.s` to see one-to-one modeling symmetry.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-mmx.s`
- Purpose: large coverage set for MMX moves, packs, arithmetic, compares, shifts, unpacks, boolean ops, and `emms`.
- Important symbols/configuration: mixes register, memory, immediate-shift, and store forms; `emms` is modeled as very expensive and side-effecting, while many MMX ALU ops are cheap but vary between port-1/5, port-0, or port-5-heavy execution.
- Dependencies/integration: validates legacy MMX scheduling/resource tables and interaction between MMX register moves and memory/store semantics.
- Risks: legacy MMX instructions often share backend code with SSE integer ops or special move/transition logic; `emms`, store forms, and boolean-throughput values (`0.33`) are likely brittle points.
- Study notes: this file shows the widest range of MMX behavior, from trivial moves to multi-uOp pack/multiply instructions, and is a good map of which MMX ops are still explicitly modeled.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-movbe.s`
- Purpose: tests byte-swapping memory transfers via `movbe` for 16/32/64-bit widths.
- Important symbols/configuration: store forms are 3 uOps, latency 2, throughput 1.00; load forms are 2 uOps, latency 6, throughput 0.50.
- Dependencies/integration: validates Broadwell treatment of endian-converting moves as more expensive than plain loads/stores, including extra store-port and execution-port use.
- Risks: these instructions are easy to accidentally fold into normal move modeling; width uniformity is part of the expected behavior here.
- Study notes: concise example of a data-movement instruction whose backend cost includes transformation work, not just memory access.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-pclmul.s`
- Purpose: verifies `pclmulqdq` register and memory-source forms.
- Important symbols/configuration: register form is 1 uOp, latency 5, throughput 1.00 on `BWPort0`; memory form adds a second uOp and load-port pressure.
- Dependencies/integration: depends on Broadwell carry-less multiply scheduling and correct immediate syntax printing.
- Risks: crypto-related instructions like `pclmulqdq` are often tuned separately from normal integer/vector multiplies; latency/throughput changes are high-signal regressions.
- Study notes: small but clear reference for single-port execution plus standard load-form expansion.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-popcnt.s`
- Purpose: tests `popcnt` for `w/l/q` register and memory forms.
- Important symbols/configuration: identical shape to `lzcnt`: register forms are 1 uOp, latency 3, throughput 1.00; memory forms are 2 uOps, latency 8.
- Dependencies/integration: validates Broadwell scalar bit-count modeling and canonical width-specific mnemonics.
- Risks: changes to shared bit-manipulation scheduling logic would likely affect both this file and `resources-lzcnt.s`.
- Study notes: good sanity pair with `lzcnt`; same port usage suggests a shared execution class in the backend model.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-prefetchw.s`
- Purpose: checks `prefetch` and `prefetchw` modeling on Broadwell.
- Important symbols/configuration: both are 1 uOp, latency 5, throughput 0.50, and flagged as both `MayLoad` and `MayStore`.
- Dependencies/integration: validates prefetch-hint classification and the choice to account only load-port pressure (`BWPort2/3`) rather than normal execution pressure.
- Risks: semantic flags are the main brittleness here; if prefetch hints are reclassified away from `MayStore`, this test changes.
- Study notes: compact example showing that `llvm-mca` treats prefetch hints as memory-affecting operations even without architectural register results.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdrand.s`
- Purpose: validates `rdrand` in 16/32/64-bit forms.
- Important symbols/configuration: all forms are 5 uOps, latency 9, throughput 1.00, and marked with side effects.
- Dependencies/integration: depends on special instruction modeling for hardware RNG, with pressure spread across ports 0/1/2/3/5/6.
- Risks: side-effect marking and multi-uOp accounting are both important; if RNG instructions are reclassified as serialization-like or microcoded differently, the golden rows will shift.
- Study notes: contrasts well with `rdseed`: `rdrand` is much heavier in uOps but far lower in modeled latency.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdseed.s`
- Purpose: checks `rdseed` 16/32/64-bit forms.
- Important symbols/configuration: all forms are 1 uOp, latency 100, throughput 0.25, side-effecting; port pressure is evenly split over ports 0/1/5/6.
- Dependencies/integration: validates Broadwell’s conservative `rdseed` model as a long-latency special instruction.
- Risks: the extremely high latency and low throughput are likely policy-driven and could change independently of ordinary execution tables.
- Study notes: useful contrast with `rdrand`; same domain, very different performance model.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse1.s`
- Purpose: broad SSE1 regression file covering scalar/vector FP arithmetic, comparisons, conversions, loads/stores, MMX interop, prefetch hints, fences, reciprocals, square roots, and control-register moves (`ldmxcsr/stmxcsr`).
- Important symbols/configuration: mixes normal ALU/vector ops with side-effecting instructions (`ldmxcsr`, `sfence`, `movntq`); division/sqrt use `BWFPDivider`; many move/logic ops are 1 uOp while conversion and horizontal-ish control operations vary more.
- Dependencies/integration: validates Broadwell SSE1 tables, including legacy MMX/SSE crossover instructions and special memory-hint/control instructions.
- Risks: this file combines many unrelated instruction classes, so backend changes in FP divider timing, memory-ordering instructions, or move lowering can all break it; canonicalization of `cmpps/cmpss` to `cmpeq*` is also checked.
- Study notes: strong reference file for understanding how `llvm-mca` mixes classic SSE FP ops with memory-order/control instructions in one instruction-table output.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse2.s`
- Purpose: very large SSE2 coverage set including FP double-precision ops, integer SIMD, conversions, loads/stores, non-temporal stores, fences, cache flush, and MMX/XMM transfer instructions.
- Important symbols/configuration: exercises many categories: `divpd/divsd` and `sqrtpd/sqrtsd` hit `BWFPDivider`; `clflush`, `lfence`, `mfence`, and `maskmovdqu` are side-effecting; packed integer shifts have separate immediate/register/memory forms with distinct uOp counts.
- Dependencies/integration: central regression file for Broadwell SSE2 scheduling/resource tables and syntax normalization across XMM/MMX/memory variants.
- Risks: breadth makes it sensitive to almost any SSE2 backend adjustment; several instructions also check conservative memory/side-effect flags, not just timing.
- Study notes: this is the best single file here for studying how Broadwell differentiates arithmetic, shuffle, conversion, cache-control, and non-temporal store behavior within one ISA extension.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse3.s`
- Purpose: tests SSE3 add/sub pairs, horizontal add/sub, `lddqu`, duplicate-move instructions, and `monitor/mwait`.
- Important symbols/configuration: `hadd*`/`hsub*` are 3–4 uOps and throughput 2.00; `monitor` and `mwait` are side-effecting with latency 100 and low throughput; `movddup/movshdup/movsldup` are cheap data-rearrangement ops.
- Dependencies/integration: validates both normal SSE3 datapath ops and special power/memory-monitor instructions in the Broadwell model.
- Risks: `monitor/mwait` metadata is especially fragile because they are unusual instructions with system behavior; horizontal ops also have distinct multi-uOp modeling that could change with scheduling-table cleanup.
- Study notes: concise file showing SSE3 split between ordinary vector dataflow instructions and architecturally special wait/monitor instructions.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse41.s`
- Purpose: covers SSE4.1 blend, dot-product, extract/insert, min/max, sign/zero-extend moves, packed multiplies, `ptest`, and rounding instructions.
- Important symbols/configuration: several instructions are multi-uOp despite simple syntax (`blendv*`, `dpp*`, `pmulld`, `round*`); store-extract forms validate store pressure and memory flags; `movntdqa` is modeled as a load-only streaming read.
- Dependencies/integration: validates Broadwell SSE4.1 scheduling classes and correct canonical printing of implicit-mask forms like `blendvpd`/`pblendvb`.
- Risks: implicit-mask instructions and dot-product instructions are easy places for mnemonic-print or operand-order regressions; many rows depend on subtle multi-uOp decomposition.
- Study notes: useful for seeing which SSE4.1 instructions are treated as simple shuffles versus genuinely heavier compound operations.

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse42.s`
- Purpose: tests scalar `crc32`, packed string-compare instructions (`pcmpestr*`, `pcmpistr*`), and `pcmpgtq`.
- Important symbols/configuration: `crc32*` forms are cheap scalar ops with memory variants adding the usual load cost; `pcmpestri/m` and `pcmpistri/m` are much heavier, multi-uOp string-comparison operations with high latency and broad port usage.
- Dependencies/integration: validates Broadwell SSE4.2 string/CRC instruction modeling and the distinction between explicit-length (`pcmpestr*`) and implicit-length (`pcmpistr*`) variants.
- Risks: the packed string instructions have dense, distinctive port distributions and high uOp counts, so even small backend model changes will cause conspicuous diffs; mnemonic canonicalization and immediate syntax are also part of the contract.
- Study notes: this file highlights how SSE4.2 mixes a simple scalar checksum family with some of the most complex SIMD compare/string instructions in the ISA.
