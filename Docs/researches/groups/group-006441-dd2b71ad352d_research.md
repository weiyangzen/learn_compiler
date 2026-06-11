## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.cpp`
Implements the AMDGPU GlobalISel register-bank legalization rule engine and materializes the full rule table for generic opcodes and AMDGPU intrinsics. The core job is: given a `MachineInstr`, its operand LLTs, and uniform/divergent information, return a `RegBankLLTMapping` plus an optional `LoweringMethodID` for cases that require instruction rewriting.

Important symbols and logic:
- `isAnyPtr`, `LLTToId`, `LLTToBId`: normalize LLTs into compact predicate IDs used by fast lookup.
- `matchUniformityAndLLT`: large switch that encodes the visible type/uniformity vocabulary (`S32`, `UniP1`, `DivB128`, `BRC`, etc.), including SGPR/VGPR-class existence checks via `SIRegisterInfo`.
- `PredicateMapping::match`: checks operand-by-operand predicate IDs, then an optional higher-level lambda.
- `SetOfRulesForOpcode::findMappingForMI`: first tries fixed-slot “fast rules” keyed from operand 0 type/uniformity, then falls back to linear scan of “slow rules”.
- Local `Predicate` wrapper: composes lambda predicates with `&&`, `||`, `!` by building a small jump-table-like representation instead of nesting lambdas.
- `RegBankLegalizeRules` constructor: a very large declarative table driven by `addRulesForGOpcs` / `addRulesForIOpcs`, with subtarget feature gates (`hasVMulU64Inst`, `hasSALUFloatInsts`, `hasScalarDwordx3Loads`, etc.) and memory-operand predicates (`isUL`, alignment, volatility, atomicity, address space).

Dependencies visible here:
- Uses `MachineUniformityInfo` and `MachineRegisterInfo` heavily.
- Depends on `GCNSubtarget` feature queries to enable/disable mappings.
- Reads `MachineMemOperand` properties for load/store legalization.
- Uses `GIntrinsic`/`Intrinsic::ID` and AMDGPU address space constants.

Integration role:
- This is the policy layer between initial bank assignment and instruction selection. It defines when uniform values stay in SGPRs, when they must move to VGPR/VCC, when waterfall/readfirstlane handling is needed, and when legalization must split/widen/scalarize an operation.

Risks and study notes:
- Fast rules are strict: once enabled for an opcode, a missing slot returns `InvalidMapping` and does not fall back to slow rules.
- The constructor is monolithic; adding a new predicate/apply/lowering enum requires synchronized updates across the header, `matchUniformityAndLLT`, fast-slot mapping, and table entries.
- `DivBRC`’s comment says it checks for a VGPR class, but the visible code calls `getSGPRClassForBitWidth`; that mismatch is worth validating.
- Memory rules are sensitive to MMO flags and alignment; small predicate changes can reroute loads between scalar loads, vector loads, widening, or splitting.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeRules.h`
Declares the rule DSL and data model used by AMDGPU register-bank legalization. This header is the contract for expressing “if operand types/uniformity look like X, force these destination/source bank mappings and optionally lower with method Y”.

Important symbols/configuration:
- `UniformityLLTOpPredicateID`: predicate vocabulary combining LLT shape and divergence state, including scalars, pointers, vectors, raw bit-width forms, and catch-alls like `DivAnyTy` and `BRC`.
- `RegBankLLTMappingApplyID`: operand actions and bank assertions, including plain bank targets (`Sgpr32`, `Vgpr64`, `Vcc`), modifiers (`UniInVgprS32`, `Sgpr32Trunc`), waterfall/readfirstlane forms, and special aggregates (`VgprV6S32`, `VgprV32S16`).
- `LoweringMethodID`: names the legalization rewrites chosen after matching, such as `SplitLoad`, `WidenMMOToS32`, `ApplyINTRIN_IMAGE`, `ScalarizeToS16`.
- `FastRulesTypes`: defines the small fixed-slot fast-path layouts.
- `RegBankLLTMapping`, `PredicateMapping`, `RegBankLegalizeRule`: the basic rule record types.
- `SetOfRulesForOpcode`: owns slow rules plus the 4-slot uniform/divergent fast tables.
- `RegBankLegalizeRules` and nested `RuleSetInitializer`: compact fluent API for populating opcode/intrinsic rule sets, with alias maps so multiple opcodes can share one rule table.

Dependencies visible here:
- LLVM ADTs (`SmallDenseMap`, `SmallVector`), `std::function`, and forward declarations for machine IR/uniformity types.
- Stores raw pointers to `GCNSubtarget` and `MachineRegisterInfo`, refreshed with `refreshRefs`.

Integration role:
- This header is the reusable description layer consumed by the `.cpp` implementation and by whichever legalization pass asks for `getRulesForOpc`.

Risks and study notes:
- Enum additions are high-maintenance because several `.cpp` switches must stay exhaustive.
- `RuleSetInitializer` asserts on duplicate rule definitions, so aliasing mistakes fail hard.
- `refreshRefs` means instances are reusable across runs, but correctness depends on callers remembering to refresh the stored pointers.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankSelect.cpp`
Implements the `AMDGPURegBankSelect` `MachineFunctionPass`, which assigns initial register banks to generic virtual registers before the legalization rules above refine or repair those choices. The selection policy is simple: uniform values and some lane masks prefer SGPR, divergent `s1` values use `VCC`, and other divergent values use VGPR.

Important symbols and logic:
- `AMDGPURegBankSelect`: registered pass with required analyses `TargetPassConfig`, `GISelCSEAnalysisWrapperPass`, and `MachineUniformityAnalysisPass`; sets the `RegBankSelected` property.
- `RegBankSelectHelper`:
  - `isTemporalDivergenceCopy`: treats a `COPY` with implicit `$exec` use as a special case that should not be considered uniform-bankable.
  - `getRegBankToAssign`: central SGPR/VGPR/VCC choice.
  - `reAssignRegBankOnDef`: when a preselected instruction already gave a def a register class, rewrites the generic def to a banked vreg and inserts a `COPY` back.
  - `constrainRegBankUse`: inserts a `COPY` to convert a preselected producer’s register-class result into the bank expected by a generic consumer.
- `getVReg`: filters to virtual register operands only.
- `runOnMachineFunction`: walks every instruction, handles `COPY` specially, assigns banks to all generic defs, and inserts copies at class/bank boundaries while keeping CSE observers active.

Dependencies visible here:
- Uses `IntrinsicLaneMaskAnalyzer`, `MachineUniformityInfo`, `SIRegisterInfo`, and register-bank info from `GCNSubtarget`.
- Uses `CSEMIRBuilder` plus GISel observers so inserted copies participate in CSE bookkeeping.

Integration role:
- This is the first bank assignment pass in the AMDGPU GlobalISel pipeline. It intentionally does not solve opcode-specific legality; it establishes a consistent SGPR/VGPR/VCC baseline so `AMDGPURegBankLegalize` can later fix instructions that cannot actually be selected with those banks.

Risks and study notes:
- The temporal-divergence heuristic is narrowly encoded as “`COPY` with exactly one implicit operand equal to `$exec`”; if that shape changes, bank choice changes.
- The pass inserts compensating copies rather than deeply restructuring mixed generic/preselected interactions, so later combines are expected to clean up.
- Comments explicitly note a tricky uniform-`s1` case where the same logical value may need both SGPR and VCC-compatible forms; this file solves it by rewriting uses/defs, not by changing uniformity analysis itself.
