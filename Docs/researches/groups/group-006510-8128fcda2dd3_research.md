## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAGHVX.cpp`

Purpose: HVX-specific DAG-to-DAG instruction selection for Hexagon. The file turns byte-oriented `VECTOR_SHUFFLE`, subvector extracts, rotates, aligns, and several HVX intrinsics into concrete HVX machine nodes, with substantial custom logic for recognizing shuffle networks and composing legal instruction sequences.

Important symbols/configuration:
- `Coloring`, `ForwardDeltaNetwork`, `ReverseDeltaNetwork`, `BenesNetwork`: routing utilities that model delta/reverse-delta/Benes permutation networks and synthesize control bytes for `V6_vdelta`, `V6_vrdelta`, `V6_vshuffvdd`, and `V6_vdealvdd`.
- `OpRef`, `NodeTemplate`, `ResultStack`: mini IR for staging selected machine nodes before materialization; supports direct `SDValue`, backreferences to prior staged results, half extraction, and undef placeholders.
- `ShuffleMask` plus `namespace shuffles`: byte-mask analysis helpers and canonical mask generators for known HVX shuffles (`vpack`, `vshuff`, `vdeal`, `vdealb4w`, `vshuffvdd`, `vdealvdd`).
- `HvxSelector`: central selector object bound to `HexagonDAGToDAGISel`, `SelectionDAG`, `HexagonTargetLowering`, and `HexagonSubtarget`. Key methods are `selectShuffle`, `selectExtractSubvector`, `selectRor`, `selectVAlign`, plus shuffle decomposition helpers `contracting`, `expanding`, `perfect`, `butterfly`, `packs`, `packp`, `vmuxs`, `vmuxp`.
- `HexagonDAGToDAGISel::ppHvxShuffleOfShuffle`: preprocess pass that folds a shuffle-of-shuffles pattern over subvectors of the same HVX pair into one larger shuffle, reducing later selector complexity.
- Gather/dual-output selectors: `SelectV65GatherPred`, `SelectV65Gather`, `SelectHVXDualOutput` map specific Hexagon intrinsics to pseudo/multi-result machine nodes and preserve memory operands.

Dependencies:
- Tightly coupled to Hexagon backend types and opcodes from `HexagonISelDAGToDAG.h`, `HexagonISelLowering.h`, `HexagonSubtarget`, and `Hexagon` opcode/subreg enums.
- Uses `SelectionDAG` APIs extensively: `getMachineNode`, `getTargetExtractSubreg`, `ReplaceNode`, `RemoveDeadNodes`, `getVectorShuffle`, `getBuildVector`.
- Depends on HVX vector length from `HexagonSubtarget::getVectorLength()`; most legality and mask math is parameterized by `HwLen`.
- Uses LLVM ADTs (`SetVector`, `BitVector`, `SmallVector`) and debug machinery for tracing.

Integration role:
- Sits after lowering/legalization but before final machine instruction emission, specializing generic or HexagonISD-marked HVX nodes into actual HVX instructions.
- Complements `HexagonISelLowering.cpp`: lowering there normalizes operations and leaves HVX shuffles/selectable nodes; this file recognizes higher-level shuffle structure and emits efficient hardware-specific sequences.
- Handles recursive/local selection carefully via `select` to avoid selecting shared subgraphs too early; this is important because HVX constant vectors and staged nodes may be created during selection.
- Preprocess hook `PreprocessHvxISelDAG` rewrites DAG patterns before normal selection begins.

Risks:
- Very mask- and index-sensitive code: many paths assume byte vectors, power-of-two lengths, half/pair relationships, or exact subvector boundaries. Off-by-one or wrong-half bugs would miscompile silently.
- `OpRef` uses packed integer flags/backreferences, including negative relative indices via sign extension; this is compact but brittle and hard to audit.
- `select` mutates the DAG while walking dominated subgraphs; correctness depends on careful dead-node cleanup and the `NullifyingVector`/deletion listener machinery.
- Fallback scalarization is correctness-oriented but expensive; if higher-level recognizers miss cases, performance may degrade sharply.
- `std::hash<SDValue>` specialization inside this TU is unusual and backend-local; worth checking for ABI/ODR assumptions if reused elsewhere.
- Gather lowering sets memrefs from intrinsic nodes onto pseudo machine nodes; any mismatch in operand ordering or volatility assumptions affects scheduling/aliasing.

Study notes:
- Read the shuffle pipeline in this order: `selectShuffle` -> `shuffs2`/`shuffp2` -> `contracting`/`packs`/`perfect`/`butterfly` -> `materialize`.
- The file reasons almost entirely in byte masks, even for pair vectors. Understanding `splitMask`, `getInputSegmentList`, `getOutputSegmentMap`, and `packSegmentMask` is key.
- `perfect` is the most algorithmically dense part: it derives transpose/deal/shuffle sequences from bit-column permutations and decomposes them into monotonic swap groups for `vshuffvdd`/`vdealvdd`.
- `butterfly` is the main generic fallback for one-source shuffles; it tries forward delta, reverse delta, then Benes.
- The preprocess `ppHvxShuffleOfShuffle` is important because it exposes larger single shuffles that the selector can optimize better than nested shuffles.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelLowering.cpp`

Purpose: target lowering for Hexagon from LLVM IR / generic SelectionDAG nodes into Hexagon-specific DAG forms. It defines calling-convention behavior, legalize/custom-lower rules, vector/scalar lowering, address/TLS lowering, atomics, inline asm handling, and DAG combines. It is the main policy file deciding which operations become HexagonISD or stay generic.

Important symbols/configuration:
- Command-line knobs: `EmitJumpTables`, `EnableHexSDNodeSched`, `MinimumJumpTables`, `ConstantLoadsToImm`, `AlignLoads`, `DisableArgsMinAlignment`.
- Calling convention helpers:
  - `CC_SkipOdd` adjusts register assignment to preserve even alignment.
  - `getVectorTypeBreakdownForCallingConv`, `handleMaskRegisterForCallingConv`, `getRegisterTypeForCallingConv` special-case `i1` vectors and HVX predicate/vector calling convention pieces.
  - `LowerFormalArguments`, `LowerCall`, `LowerCallResult`, `LowerReturn`, `CanLowerReturn` implement Hexagon/HVX call ABI behavior, including musl-specific varargs handling.
- Lowering entry points for many custom nodes: `LowerVECTOR_SHUFFLE`, `LowerVECTOR_SHIFT`, `LowerBUILD_VECTOR`, `LowerEXTRACT_*`, `LowerINSERT_*`, `LowerBITCAST`, `LowerLoad`, `LowerStore`, `LowerGlobalTLSAddress`, `LowerGLOBALADDRESS`, `LowerConstantPool`, `LowerJumpTable`, `LowerVASTART`, `LowerVACOPY`, `LowerEH_RETURN`, `LowerSETCC`, `LowerVSELECT`, `LowerPREFETCH`, `LowerINLINEASM`, `LowerUAddSubO`, `LowerUAddSubOCarry`.
- Constructor `HexagonTargetLowering::HexagonTargetLowering(...)` is the core configuration block: it registers classes, action tables, promotion/expansion/custom rules, indexed load/store legality, vector preferences, DAG combine hooks, and HVX lowering initialization.
- Small-vector/non-HVX vector helpers: `buildVector32`, `buildVector64`, `extractVector`, `insertVector`, predicate expansion/contraction, `getCombine`, `appendUndef`, `getZero`.
- Alignment and memory helpers: `validateConstPtrAlignment`, `replaceMemWithUndef`, `LowerUnalignedLoad`, `shouldReduceLoadWidth`, `allowsMemoryAccess*`, `getPostIndexedAddressParts`.
- DAG combine and legalization support: `PerformDAGCombine`, `ReplaceNodeResults`, `LowerOperation`, `LowerOperationWrapper`, `getPreferredVectorAction`, `getCustomOperationAction`.

Dependencies:
- Broadly depends on Hexagon backend components: `HexagonSubtarget`, `HexagonTargetMachine`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `HexagonTargetObjectFile`, Hexagon-generated calling-convention tables, and HVX-specific helpers initialized via `initializeHVXLowering()`.
- Relies on SelectionDAG/TargetLowering framework contracts for legality, lowering, type expansion, and memoperand semantics.
- Uses LLVM IR constructs directly for TLS, inline asm, atomics, diagnostics, and intrinsic classification.
- Some behavior is subtarget-conditional: `useHVXOps`, `useHVX64BOps`, `useHVX128BOps`, `hasV60Ops`, `hasV66Ops`, `hasV67Ops`, `isEnvironmentMusl`, `useSmallData`, `useLongCalls`.

Integration role:
- This is the backend’s main bridge from LLVM DAG semantics to Hexagon-specific DAG and ABI conventions.
- It prepares HVX nodes for the dedicated selector in `HexagonISelDAGToDAGHVX.cpp` by marking HVX ops legal/custom and routing HVX lowering through `LowerHvxOperation`, `LowerHvxOperationWrapper`, `ReplaceHvxNodeResults`, `PerformHvxDAGCombine`, `initializeHVXLowering`.
- It also ensures non-HVX vectors and scalar operations use either native Hexagon instructions or controlled expansions, rather than generic lowering that might miss target-specific opportunities.
- Calling-convention and varargs logic here determine frame layout and live-ins that later passes assume.

Risks:
- Large policy surface: small changes in action tables or ABI handling can cause broad regressions in legality, calling convention correctness, or codegen shape.
- Musl varargs handling is special and stateful (`FirstVarArgSavedReg`, saved-area frame indices); easy place for ABI breakage.
- Predicate/bool-vector lowering is subtle: legal predicate registers carry replicated bits, so conversions through `P2D`, `D2P`, `C2_tfrpr`, `C2_tfrrp`, and `expandPredicate`/`contractPredicate` must stay consistent.
- Unaligned load/store handling can replace accesses with traps for constant misalignment and may synthesize wider loads plus `VALIGN`; correctness depends on memoperand alignment/range assumptions.
- `LowerVECTOR_SHUFFLE` only handles small non-HVX vectors with hardcoded byte-mask patterns; unsupported shape falls back to generic expansion, which may be correct but less efficient.
- Tail-call eligibility is intentionally conservative and also constrained later by stack-passed arguments; behavior may surprise if only reading the early predicate.
- TLS lowering is split across static/PIC and several TLS models; relocation flag mistakes would be target-ABI bugs.

Study notes:
- Start with the constructor to understand what the backend treats as legal, custom, promoted, or expanded. That explains almost every later lowering path.
- For vector support, separate two worlds:
  - non-HVX small vectors handled locally in this file;
  - HVX vectors delegated to HVX-specific helpers and selector code.
- Predicate vectors (`v2i1/v4i1/v8i1`) are not ordinary packed bitvectors semantically; study `extractVectorPred`, `insertVectorPred`, `expandPredicate`, `contractPredicate`, and the calling-convention mask helpers together.
- The load/store path is worth tracing end-to-end: `LowerLoad`/`LowerStore` -> alignment validation -> `LowerUnalignedLoad` or store expansion -> later indexed/legal memory selection.
- `LowerOperation` and `PerformDAGCombine` are the best maps of active custom behavior.
- The file includes several usability-oriented diagnostics and canonicalizations, not just instruction selection: misaligned constant-address traps, LR-clobber detection in inline asm, load-width reduction restrictions for small-data globals.
