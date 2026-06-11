## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp`

This chunk implements much of LLVM’s X86-specific `TargetTransformInfo` cost model. It answers optimizer cost queries using X86 subtarget features, legalized machine value types, and hand-maintained instruction cost tables. The visible code is performance-model infrastructure, not instruction selection itself.

Important symbols and configuration:
- `CostKindCosts` stores separate costs for `TCK_RecipThroughput`, `TCK_Latency`, `TCK_CodeSize`, and `TCK_SizeAndLatency`, returning `std::nullopt` for unspecified entries.
- `CostKindTblEntry` and `TypeConversionCostKindTblEntry` adapt generic LLVM cost-table helpers to the four-cost-kind model.
- `X86TTIImpl::getPopcntSupport`, cache size/associativity, register class/count, register bit width, load/store vector width, and interleave factor expose basic target properties from `ST`.
- `getArithmeticInstrCost` is a large X86 arithmetic model. It legalizes types through `getTypeLegalizationCost`, maps LLVM opcodes to ISD opcodes through `TLI`, then checks feature-specific tables in priority order: GFNI, AVX512 variants, AVX2, AVX, XOP, SSE levels, SLM/GLM special costs, and scalar X86/X64 fallbacks.
- `getShuffleCost` models vector shuffle kinds, including broadcasts, transposes, subvector extract/insert, in-lane shuffles, split-vector legalization, and feature-specific shuffle instructions such as `vpermb`, `vpermt2*`, `vperm*`, `pshufb`, `palignr`, `shufps`, and blends.
- `getCastInstrCost` contains extensive conversion tables for AVX512BW/DQ/F/VL, AVX2, AVX, F16C, SSE4.1, and SSE2. It distinguishes direct simple `MVT` matches from legalized-type fallbacks.
- `getCmpSelInstrCost` models compare/select, adding predicate-specific expansion costs for unsupported vector comparisons and then checking feature tables.
- `getIntrinsicInstrCost` maps LLVM intrinsics such as `abs`, `bitreverse`, `bswap`, `ctlz`, `cttz`, `ctpop`, `fshl`, `fshr`, saturating arithmetic, min/max, sqrt, and overflow intrinsics to ISD-like cost entries.
- `getAtomicMemIntrinsicMaxElementSize` reports `16`.
- `getVectorInstrCost` begins modeling extract/insert element costs, including variable-index stack lowering, `vXi1` extraction via `MOVMSK`, split-vector register moves, and cheap `pinsr`/`pextr`/`insertps`-style cases. The chunk ends mid-function.

Dependencies and integration role:
- Depends heavily on `X86Subtarget` feature predicates through `ST`, including `hasAVX512`, `hasBWI`, `hasDQI`, `hasAVX2`, `hasAVX`, `hasXOP`, `hasSSE*`, `hasGFNI`, `hasBMI`, `hasLZCNT`, `hasPOPCNT`, `useSLMArithCosts`, and `useGLMDivSqrtCosts`.
- Uses `TargetLowering` (`TLI`) for opcode-to-ISD mapping and LLVM type legalization.
- Uses LLVM IR/type utilities (`Type`, `VectorType`, `FixedVectorType`, `CmpInst`, `IntrinsicCostAttributes`, `InstructionCost`) and cost lookup helpers from `llvm/CodeGen/CostTable.h`.
- This file feeds LLVM middle-end decisions such as vectorization, SLP, loop interleaving, intrinsic expansion, and instruction combining profitability for X86.

Notable behavior:
- Multiplication by powers of two is modeled as shifts, and negative powers of two as shift plus negate/subtract.
- Signed division/remainder by power-of-two constants is modeled as shift/add sequences; unsigned division/remainder by powers of two becomes shift/and.
- Vector division without favorable constant lowering is deliberately made very expensive to discourage vectorization.
- Constant or foldable broadcast loads can be free on AVX/AVX2 paths.
- `bfloat` shuffle costs are treated like `half`.
- Sign-extending vector compare masks can be free on non-AVX512 or some non-BWI paths when extending back to the comparison element width.
- `f16` conversions not covered by hardware tables are assigned an arbitrary high libcall-like cost of `64`.
- Fast-math `noNaNs` can reduce `FMAXNUM`/`FMINNUM` intrinsic costs to a single instruction.
- Scalar `bswap` may be free when folded into load/store with fast `MOVBE`.

Risks:
- The cost tables are dense, feature-ordered, and partially overlapping; ordering changes can silently affect optimizer choices.
- Many numbers are heuristic or based on representative CPUs, scheduler models, or comments such as Agner Fog references. They are not guaranteed to match every CPU under a feature set.
- Some entries only specify reciprocal throughput, leaving other cost kinds unspecified and falling through.
- Several comments mark incomplete modeling, including overflow vector intrinsics, AVX512DQ/VL cast coverage, and shuffle/legalization FIXME cases.
- Recursive cost queries are used for lowered idioms; changes must avoid accidental cycles or inconsistent legalization assumptions.
- Partial chunk ends inside `getVectorInstrCost`, so later extract/insert logic is not visible here.

Study notes:
- Read this as optimizer policy: it estimates profitability, not exact codegen.
- When adding a new X86 feature cost, check both direct simple-MVT tables and legalized fallback tables.
- For vector code, always consider legalization multiplier `LT.first`; many returned costs are table cost multiplied by the number of legal parts.
- Cost kind matters: throughput, latency, code size, and size-plus-latency are intentionally different models.
- Tests for this area should inspect optimizer decisions and generated code patterns, especially for vectorization, shuffles, casts, and intrinsic lowering.
