## `sources/llvm-project/llvm/lib/Target/ARM/ARMFastISel.cpp`
Purpose: ARM backend implementation of LLVM `FastISel`, providing a fast but incomplete instruction-selection path from LLVM IR to `MachineInstr` for common scalar ARM/Thumb cases. It is heavily feature-gated and falls back to SelectionDAG whenever legality, ABI, or complexity exceeds what this file handles.

Important symbols/configuration:
- `Address`: small helper abstraction for memory operands with either register base or frame-index base plus signed offset.
- `ARMFastISel`: owns subtarget/context handles (`Subtarget`, `TII`, `TLI`, `TM`, `AFI`, `isThumb2`) and overrides the main FastISel hooks: `fastSelectInstruction`, `fastMaterializeConstant`, `fastMaterializeAlloca`, `tryToFoldLoadIntoMI`, `fastLowerArguments`.
- `#include "ARMGenFastISel.inc"`: tablegen-generated target-specific helpers are part of the selector surface.
- Core emission helpers: `fastEmitInst_*`, `ARMEmitLoad`, `ARMEmitStore`, `ARMEmitCmp`, `ARMEmitIntExt`, `ARMMaterialize*`, `ARMLowerPICELF`, `AddOptionalDefs`.
- Call/ABI path: `CCAssignFnForCall`, `ProcessCallArgs`, `FinishCall`, `SelectCall`, `ARMEmitLibcall`.
- Control-flow and conversion selectors: `SelectBranch`, `SelectCmp`, `SelectSelect`, `Select{FPExt,FPTrunc,IToFP,FPToI,Trunc,IntExt,Shift}`.

Dependencies:
- ARM backend internals: `ARMSubtarget`, `ARMBaseInstrInfo`, `ARMCallingConv`, `ARMConstantPoolValue`, `ARMMachineFunctionInfo`, `ARMAddressingModes`, `ARMBaseInfo`.
- Generic codegen infrastructure: `FastISel`, `MachineInstrBuilder`, `CCState`, `MachineConstantPool`, `TargetLowering`, `FunctionLoweringInfo`.
- IR-side legality and constants handling via `Type`, `Constant`, `IntrinsicInst`, `DataLayout`.
- ABI/calling convention tables such as `RetCC_ARM_AAPCS_VFP`, `CC_ARM_APCS`, etc.

Integration role:
- Sits on the fast path used only when `ARMSubtarget::useFastISel()` is enabled in `ARM::createFastISel`.
- Emits ARM/Thumb/Thumb2 machine instructions directly, including predicates/CPSR plumbing through `AddOptionalDefs`.
- Handles limited PIC/global materialization, constant-pool loads, small `memcpy` inline expansion, and simple argument lowering for up to four integer args in registers.
- Optimizes a small load+extend pattern in `tryToFoldLoadIntoMI` by replacing extend instructions with directly sign/zero-extending loads.

Risks:
- Coverage is intentionally narrow: many paths bail out for vectors, aggregates, atomics, varargs, unusual attributes, multi-register returns, unsupported address spaces, soft-float gaps, TLS/PIC corner cases, and Thumb1 limitations.
- Feature sensitivity is high: code paths differ on `isThumb2`, VFP availability, `useMovt`, PIC mode, hard/soft float ABI, execute mode, and ELF/Mach-O behavior.
- Several explicit `FIXME`/`TODO` notes mark unsupported or fragile areas: 64-bit moves, unaligned f64 memory ops, custom vector arg lowering, load/store addressing simplifications, memmove conservatism, and fast TLS support.
- Predicate/CPSR handling is subtle; `AddOptionalDefs`, optional-def detection, and NEON predicate insertion depend on exact instruction metadata and may be easy to regress.

Study notes:
- This file is best read as clusters: constant/address materialization, load/store selection, compare/branch lowering, call ABI lowering, then miscellaneous conversions.
- The main design pattern is “try a narrow legal fast path; otherwise return `false` and let SelectionDAG do the real work.”
- `ARMSimplifyAddress` and `AddLoadStoreOperands` are central for understanding how IR pointer expressions become ARM addressing forms.
- `ProcessCallArgs`/`FinishCall` show how FastISel reuses normal ARM calling-convention assignment machinery rather than reimplementing ABI layout.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.h`
Purpose: shared ARM CodeGen/MC helper declarations for feature-sensitive instruction checks, currently centered on determining whether a Thumb instruction is eligible to appear inside an ARMv8 IT block.

Important symbols/configuration:
- `template<typename InstrType> bool IsCPSRDead(const InstrType *Instr);`: declaration only; implementation is elsewhere and abstracts over `MachineInstr`/`MCInst`.
- `template<typename InstrType> inline bool isV8EligibleForIT(const InstrType *Instr)`: hardcoded opcode whitelist with operand/flag checks.
- Uses opcode classes from `ARM::...` and inspects specific operand indices to reject PC-using forms and require dead CPSR where relevant.

Dependencies:
- `MCTargetDesc/ARMMCTargetDesc.h` for opcode/register enum definitions.
- Any `InstrType` must provide `getOpcode()` and `getOperand()` in the same style as `MachineInstr`/`MCInst`.

Integration role:
- Encodes ARMv8 IT-block legality policy in one place shared by MC and codegen layers.
- Helps later passes/assemblers/disassemblers decide whether legacy Thumb instructions remain acceptable under ARMv8 constraints.

Risks:
- The logic is entirely opcode-list driven; new opcodes or changed operand layouts require manual updates here.
- Operand index assumptions are brittle, especially for “conditionally deprecated” instructions checking `getOperand(0/1/2)`.
- Correctness depends on `IsCPSRDead` matching the actual instruction form and flag semantics.

Study notes:
- The split between “always OK”, “OK only if CPSR is dead”, and “OK unless PC is referenced” reflects ARMv8 tightening of IT usage rather than generic predication rules.
- Because this is templated over both `MachineInstr` and `MCInst`, it is part policy layer and part API contract.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.td`
Purpose: TableGen source defining ARM subtarget features, architecture levels, and implication relationships. This is the declarative source of much of `ARMSubtarget` capability state and target parser feature handling.

Important symbols/configuration:
- `ModeThumb`, `ModeSoftFloat`, `ModeBigEndianInstructions`: mode toggles rather than ISA extensions.
- `class Extension<...>`: shared wrapper around `SubtargetFeature` adding `ArchExtKindSpelling` metadata for target parsing.
- `multiclass VFPver<...>`: generates VFP version variants (`_SP`, `_D16`, `_D16_SP`, full) and their implication graph.
- Feature families include FP/NEON/MVE (`FeatureVFP*`, `FeatureNEON`, `HasMVE*`), crypto (`FeatureAES`, `FeatureSHA2`, `FeatureCrypto`, `FeaturePACBTI`), memory/atomics (`FeatureDB`, `FeatureAcquireRelease`, `FeatureStrictAlign`, `FeatureAtomics32`), codegen tuning (`FeatureFuseAES`, `FeatureAvoidPartialCPSR`, `FeatureLongCalls`, `FeatureNoMovt`), and architecture levels (`HasV4TOps` through `HasV9_7aOps`).
- ABI/codegen-affecting flags are mixed in with ISA flags, e.g. `FeatureReserveR9`, `FeatureAAPCSFrameChain`, `FeatureExecuteOnly`, `FeatureNoNegativeImmediates`.

Dependencies:
- TableGen `SubtargetFeature` machinery.
- Shared ARM/AArch64 target parser backend, noted in comments.
- Later generated code is consumed by ARM subtarget construction, feature parsing, scheduling heuristics, and backend predicates.

Integration role:
- This file is the authoritative feature implication graph for ARM backend behavior.
- It feeds generated subtarget predicates used throughout codegen, including the fast isel file above and machine passes such as the AES erratum workaround.
- Architecture version defs build the cumulative ISA ladder, while tuning features influence instruction selection and scheduling decisions without changing ISA exposure.

Risks:
- The implication graph is dense; accidental omission or over-implication can silently enable/disable backend behavior across many files.
- Some flags are ABI-visible or compatibility-sensitive (`atomics-32`, `reserve-r9`, `aapcs-frame-chain`, `long-calls`), so changes are not merely performance tweaks.
- Comments note architectural subtleties, e.g. `FeatureNEONForFP` requiring denormal-insensitivity and `FeatureNoNegativeImmediates` changing instruction canonicalization behavior.

Study notes:
- Read this as three layers: ISA level (`HasV*Ops`), extension blocks (`Feature*`), and microarchitectural/codegen policy toggles.
- `VFPver` is the main abstraction worth understanding; it avoids duplicating the cross-product of VFP register-count and precision variants.
- The later architecture defs show how ARMv9 levels inherit both prior v9 and equivalent v8.x capability chains.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFixCortexA57AES1742098Pass.cpp`
Purpose: post-isel ARM `MachineFunctionPass` that inserts a defensive `VORRq qN, qN, qN` before AES instructions to work around Cortex-A57 erratum 1742098 / Cortex-A72 erratum 1655431 when an AES input register may have been last written by a narrow partial update.

Important symbols/configuration:
- `ARMFixCortexA57AES1742098 : MachineFunctionPass`: requires `NoVRegs`, preserves CFG, depends on `ReachingDefInfoWrapperPass`.
- `AESFixupLocation`: records insertion block, insertion point, and the AES operand needing sanitization.
- `isFirstAESPairInstr`: only `ARM::AESD` and `ARM::AESE` trigger analysis.
- `isSafeAESInput`: whitelist-based classifier for instructions known to fully define the relevant vector register; accepts many AES, bitwise, VMOV, and VLD forms, often only when predicated `AL`.
- `analyzeMF`: uses `ReachingDefInfo::getGlobalReachingDefs` plus live-in checks to decide whether to insert fixups adjacent to the AES use, at function entry, or immediately after a single unsafe defining instruction.
- `insertAESFixup`: emits `ARM::VORRq` with def and two killed uses of the same register, preserving renamable state.

Dependencies:
- ARM backend opcode/register info via `ARMBaseInstrInfo`, `ARMBaseRegisterInfo`, `ARMSubtarget`.
- Generic machine pass infrastructure and `ReachingDefAnalysis`.
- Relies on subtarget predicates `hasAES()` and `fixCortexA57AES1742098()` to activate.

Integration role:
- Runs only when the target both supports AES and requests the erratum workaround feature.
- Operates after virtual registers are gone, making physical-register reaching-def reasoning explicit.
- Repairs microarchitectural safety without changing logical values, by forcing a full-width vector rewrite before the vulnerable AES op.

Risks:
- The safety classifier is conservative and whitelist-based; missed safe forms cause extra fixups, while missed unsafe forms would be correctness bugs for affected CPUs.
- Live-in and multi-def paths are intentionally over-conservative, so loops or merge-heavy CFGs may get more fixups than strictly necessary.
- There is no deduplication of equivalent fixups if multiple operands/paths choose the same insertion site.
- The pass asserts a specific AES operand format (`3` explicit operands, `1` explicit def); backend opcode format changes would require updates.

Study notes:
- The core reasoning is “ensure at least one known full-width write exists between any potentially partial write and `AESE/AESD`.”
- `analyzeMF` is the key function: it separates three cases cleanly: live-in, single unsafe reaching def, and multiple/unknown unsafe reaching defs.
- The inserted `VORRq` is chosen because it rewrites all 128 bits while being value-preserving, which is exactly the microarchitectural workaround needed.
