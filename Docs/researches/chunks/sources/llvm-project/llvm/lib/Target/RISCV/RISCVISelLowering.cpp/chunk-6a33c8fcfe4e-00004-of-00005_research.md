## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose:**  
This chunk implements a large part of RISC-V SelectionDAG lowering behavior: target-specific DAG combines, known-bit/sign-bit reasoning, custom pseudo expansion, ABI argument/return lowering, inline asm constraints, atomic expansion, memory access preferences, and vector/RVV-specific combines.

**Important symbols and behavior:**

- `RISCVTargetLowering::PerformDAGCombine` is the central combine dispatcher. It rewrites scalar, FP, vector, RVV, P-extension, and vendor-extension patterns into cheaper or more target-native nodes.
- Combine helpers optimize:
  - arithmetic/shift patterns: `performSRACombine`, `performSHLCombine`, `combineMinMaxToSat`
  - condition/select patterns: `combine_CC`, `tryDemorganOfBooleanCondition`, `performSELECTCombine`, `performVSELECTCombine`
  - vector construction/shuffle/load patterns: `performBUILD_VECTORCombine`, `performCONCAT_VECTORSCombine`, `performVECTOR_SHUFFLECombine`, `performINSERT_VECTOR_ELTCombine`
  - RVV widening/FMA/dot-product forms: `combineToVWMACC`, `combineVdot4aAccum`, `performVFMADD_VLCombine`, `performVECREDUCECombine`
  - truncate-to-saturating vector clips: `combineTruncToVnclip`, `combineTruncOfSraSext`
  - population-count lowering to `VCPOP_VL`: `combineToVCPOP`
- Gather/scatter handling includes signed-index legalization, narrowing, shuffle replacement, wider-operation matching, and VP gather/scatter support through `legalizeScatterGatherIndexType`, `matchIndexAsShuffle`, and `matchIndexAsWiderOp`.
- `computeKnownBitsForTargetNode`, `ComputeNumSignBitsForTargetNode`, `SimplifyDemandedBitsForTargetNode`, and `canCreateUndefOrPoisonForTargetNode` teach generic DAG logic about RISC-V target nodes such as `SELECT_CC`, `CZERO_*`, `READ_VLENB`, word shifts/divides, `SATI`, `USATI`, `FCLASS`, `VCPOP_VL`, and vector intrinsics.
- Custom inserter code lowers machine pseudos:
  - `ReadCounterWide` emits a retry loop on RV32.
  - `SplitF64Pseudo` / `BuildPairF64Pseudo` move f64 through stack slots, with endian handling.
  - quiet FP compare pseudos save/restore `FFLAGS`.
  - select pseudos expand into branch-and-PHI control flow, including cascaded-select optimization.
  - vector/floating round pseudos expand through compare, convert, sign-restore, and PHI sequences.
- ABI lowering:
  - `LowerFormalArguments`, `LowerCall`, and `LowerReturn` implement RISC-V calling convention lowering.
  - Helpers convert between ABI location types and value types, including custom f16/bf16/f32/f64 moves, fixed/scalable vector conversion, RV32 f64 splitting, packed P-extension vector pairs, indirect args, varargs save area, musttail indirect-arg forwarding, and interrupt function validation.
- Inline asm support maps constraints such as `r`, `f`, `R`, `vr`, `vd`, `vm`, compressed-register constraints, ABI register aliases, FP register aliases, and vector register aliases.
- Atomic lowering chooses between native atomics, masked intrinsics, compare-exchange expansion, and fences based on operation, size, ordering, and subtarget features such as `Zabha`, `Zacas`, `Zaamo`, `Zalrsc`, `Ztso`, and forced atomics.
- Memory lowering decisions include indexed/pre/post-indexed address modes for vendor extensions, misaligned-access policy, optimal vector memop type, jump-table encoding, libcall extension policy, and multiply-by-constant profitability.

**Dependencies and integration role:**

- Heavily depends on LLVM SelectionDAG APIs, `RISCVSubtarget`, `RISCVISD` node definitions, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVMachineFunctionInfo`, calling convention analyzers `CC_RISCV` / `RetCC_RISCV`, target intrinsics, and RVV type helpers.
- This file bridges target-independent IR/DAG semantics to RISC-V-specific DAG nodes and machine pseudos before instruction selection and after instruction selection.
- Subtarget feature checks are central: many transforms are gated on RVV, P extension, Zbb/Zfh/Zfinx/Zdinx, Ztso, atomics extensions, and vendor features.

**Risks and sharp edges:**

- Many combines rely on exact operand order, `hasOneUse()`, mask/VL equality, passthru being `undef`, or legal type checks. Small canonicalization changes elsewhere can disable or misfire patterns.
- Strict FP paths are intentionally avoided in some combines; changing them risks exception/rounding behavior.
- Custom inserters mutate CFG and PHIs; errors there can break machine CFG correctness, debug value placement, or call-frame state.
- ABI code has high risk around musttail, indirect arguments, split vectors, varargs, endian swaps, reserved registers, and interrupt attributes.
- Atomic and fence expansion must preserve ordering exactly; feature gating is correctness-critical.
- Vector memory combines must preserve chains, memory operands, alignment, masks, VL, and poison/undef assumptions.

**Study notes:**

- Read `PerformDAGCombine` as the index for target combine behavior, then follow helper functions by opcode family.
- For ABI behavior, study `LowerFormalArguments`, `LowerCall`, and `LowerReturn` together; they share custom type conversion and split-value conventions.
- For RVV codegen, focus on mask/VL conventions, fixed-to-scalable vector container conversions, and passthru semantics.
- For machine pseudos, trace from `EmitInstrWithCustomInserter` to each `emit*` helper to understand final CFG/instruction expansion.
