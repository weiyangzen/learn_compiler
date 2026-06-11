## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

Partial chunk of `TargetLowering.cpp` implementing generic `SelectionDAG` legalization/expansion paths when a target lacks direct support or when a cheaper canonical lowering exists.

Purpose:
- Lowers integer div/rem by constants into magic-multiply, shifts, rotates, and compare/select sequences: `BuildSDIV`, `BuildUDIV`, `buildSDIVPow2WithCMov`, `buildUREMEqFold`, `buildSREMEqFold`, plus wide-constant helpers like `expandDIVREMByConstant`, `expandUDIVREMByConstantViaUREMDecomposition`, and `expandUDIVREMByConstantViaUMulHiMagic`.
- Rewrites/expands many generic DAG ops into target-legal pieces: funnel shifts/rotates, `CLMUL*`, count-leading/trailing zeros, popcount, bit reverse/byte swap, min/max, saturating add/sub/shift, average/absolute-difference, overflow-detecting add/sub/mul, reductions, fixed-point mul/div, FP-to-int saturation, unaligned/scalarized vector memory ops, and TLS emulation.
- Contains FP-specific canonicalization and classification support: `getSqrtInputTest`, `getNegatedExpression`, `expandFCANONICALIZE`, `expandCONVERT_FROM_ARBITRARY_FP`, `expandFP_TO_{SINT,UINT}`, `expandUINT_TO_FP`, `expandFMIN*`/`FMAX*`, and `expandIS_FPCLASS`.

Important symbols/configuration:
- Central dependency is `SelectionDAG` node construction plus legality probes like `isOperationLegalOrCustom`, `isTypeLegal`, `getTypeToTransformTo`, `getSetCCResultType`, `getShiftAmountTy`, and `DAG.computeKnownBits`.
- Constant-division lowering uses `SignedDivisionByConstantInfo` / `UnsignedDivisionByConstantInfo` and `APInt` arithmetic heavily; many transforms are gated by target hooks and legalization phase booleans (`IsAfterLegalization`, `IsAfterLegalTypes`).
- Vector-aware helpers include `turnVectorIntoSplatVector`, `expandVP*` variants, `getLegalMaskAndStepVector`, `clampDynamicVectorIndex`, and scalable/fixed-length checks.
- Memory/legalization helpers depend on endianness and ABI layout: `scalarizeVectorLoad/Store`, `expandUnalignedLoad/Store`, `IncrementMemoryAddress`, `getVectorSubVecPointer`.
- Emulated TLS lowering is explicit via `LowerToTLSEmulatedModel`, constructing `__emutls_v.<name>` and calling `__emutls_get_address`.

Dependencies/integration role:
- This code is the generic fallback layer between IR-like DAG ops and target-specific instruction selection. It assumes target backends override legality/custom hooks; when they do not, these routines synthesize legal DAGs.
- Interacts with DAG combine/legalize pipelines through `Created` worklists, `DAGCombinerInfo`, strict/non-strict FP opcodes, and careful avoidance of illegal intermediate types after type legalization.
- Several algorithms cite Hacker’s Delight / compiler-rt-derived formulas, so this file is a repository of target-independent lowering recipes rather than target policy itself.

Risks and edge cases visible here:
- Semantics are delicate around poison/undef, signed zero, NaN/sNaN, denormals, exact division flags, and strict FP. Many transforms explicitly bail out when semantics cannot be preserved.
- Wide integer and vector expansions can explode in cost; code contains multiple guardrails (`canNarrowCLMULToLegal`, halving depth limits, size-opt bailout, scalarization fallbacks).
- Endianness materially affects split/merge load/store logic and wide multiply/libcall packing.
- Some transforms only support narrow cases: `expandFP_TO_SINT` only `f32 -> i64`; `expandUINT_TO_FP` only `i64 -> f64`; arbitrary-FP conversion supports only listed float8/float6/float4 source semantics in this chunk.
- Scalable vectors are often rejected or fatal in generic expansion paths (`scalarizeVectorLoad/Store`, reduction/fmin expansion cases), so callers must avoid these paths or split earlier.

Study notes:
- The main pattern is “query legality first, then choose the cheapest structurally correct synthesis.” Reading one family end-to-end (`BuildUDIV` or `expandCTTZ`) gives a good template for the rest.
- Division/remainder lowering is split across three styles: power-of-two special cases, magic-number multiplication, and decomposition for wide-by-constant cases.
- FP logic is split by semantic constraints more than by opcode: strictness, NaN propagation, denormal mode, and signed-zero behavior drive most branching.
- The file is a strong map of what LLVM considers canonical generic SelectionDAG expansions; target backends can often be understood by seeing which of these hooks they legalize/customize away.
