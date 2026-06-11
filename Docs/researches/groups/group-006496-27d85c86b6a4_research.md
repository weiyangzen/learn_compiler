## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantIslandPass.cpp`
- Purpose: late `MachineFunctionPass` that rewrites CSKY constant-pool use into scattered `CONSTPOOL_ENTRY` “islands” and lengthens branches when PC-relative ranges are exceeded; core state is `BBInfo`, `WaterList`, `CPUsers`, `CPEntries`, and `ImmBranches`.
- Important flow: `runOnMachineFunction` does initial end-of-function placement, scans blocks in `initializeFunctionInfo`, then iterates fixed-point over `handleConstantPoolUser` and `fixupImmediateBr`; placement relies on “water” blocks (non-fallthrough points), `HighWaterMark` monotonic movement, block splitting via `splitBlockBeforeInstr`, and offset recomputation with `adjustBBOffsetsAfter`.
- Integration, risks, study notes: tightly coupled to `CSKYInstrInfo::getInstSizeInBytes`, `CSKYMachineFunctionInfo::isLRSpilled`, `MachineConstantPool`, and branch opcodes/ranges; notable risks are many TODOs for 16-bit branch support, hardcoded convergence cap of 30 iterations, conservative-but-manual offset accounting, and empty island blocks left behind by `removeDeadCPEMI`.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.cpp`
- Purpose: implements target-specific `MachineConstantPoolValue` subclasses for globals/constants (`CSKYConstantPoolConstant`), external symbols (`CSKYConstantPoolSymbol`), machine basic blocks (`CSKYConstantPoolMBB`), and jump tables (`CSKYConstantPoolJT`).
- Important symbols: `getModifierText` prints relocation modifiers, each subclass provides `Create`, `addSelectionDAGCSEId`, `print`, and `getExistingMachineCPValue`; the base class intentionally leaves direct `getExistingMachineCPValue` unreachable.
- Integration, risks, study notes: these objects are created by ISel lowering for PIC/TLS/constpool address materialization and then deduplicated through `MachineConstantPool`; high-risk detail is `CSKYConstantPoolSymbol` constructing `std::string S` from `strdup(S)`, which leaks the duplicated buffer, and the CSE/dedup key only reflects a subset of fields defined in the header.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.h`
- Purpose: declares the CSKY constant-pool value hierarchy and the `CSKYCPKind` / `CSKYCPModifier` enums that encode relocation flavor and payload kind.
- Important symbols/configuration: base `CSKYConstantPoolValue` stores `Kind`, `PCAdjust`, `Modifier`, `AddCurrentAddress`, and `LabelId`; `getExistingMachineCPValueImpl` linearly scans `MachineConstantPool` entries and deduplicates by subclass `equals`, while `classof` helpers partition subclasses by `Kind`.
- Integration, risks, study notes: this is the bridge between SelectionDAG lowering and later constant-island/asm emission logic; important risk is that base equality and CSE ID omit `Kind` and `AddCurrentAddress`, so semantically different entries can collide if payload/modifier/label happen to match.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.cpp`
- Purpose: owns stack-frame layout and prologue/epilogue generation for CSKY, including FP/BP decisions, stack realignment, callee-save spills, call-frame pseudos, and frame-index base selection.
- Important symbols: `determineFrameLayout`, `emitPrologue`, `emitEpilogue`, `determineCalleeSaves`, `adjustReg`, and `getFrameIndexReference`; `R8` is the frame pointer, `R7` the dedicated base pointer for var-sized objects, and `R14` the stack pointer.
- Integration, risks, study notes: depends on `CSKYMachineFunctionInfo` bookkeeping, `CSKYInstrInfo` immediate-materialization helpers, `MachineFrameInfo`, and `RegScavenger`; notable behaviors are forced LR spilling for large functions to enable far-branch repair, interrupt handlers saving broad caller-saved/FP sets, and multiple FIXME-level assumptions that each callee-save spill/restore is one instruction.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.h`
- Purpose: declares the `TargetFrameLowering` subclass and its override surface for CSKY frame management.
- Important symbols/configuration: public hooks are `emitPrologue`, `emitEpilogue`, `getFrameIndexReference`, `determineCalleeSaves`, callee-save spill/restore helpers, `hasBP`, `hasReservedCallFrame`, and `eliminateCallFramePseudoInstr`; private helpers are `determineFrameLayout` and `adjustReg`.
- Integration, risks, study notes: `assignCalleeSavedSpillSlots` reverses `CSI` before default assignment, so spill ordering is intentionally customized; reading this header first gives the control points, then the `.cpp` explains the ABI- and subtarget-specific policy.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelDAGToDAG.cpp`
- Purpose: final SelectionDAG-to-machine-instruction selector, layering CSKY-specific custom selection on top of the generated matcher in `CSKYGenDAGISel.inc`.
- Important symbols: `Select` special-cases `UADDO_CARRY`, `USUBO_CARRY`, `GLOBAL_OFFSET_TABLE`, `FrameIndex`, `CSKYISD::BITCAST_TO_LOHI`, and inline asm; helpers `selectAddCarry`, `selectSubCarry`, `selectBITCAST_TO_LOHI`, and `selectInlineAsm` map carry semantics and 64-bit pair handling onto CSKY machine ops.
- Integration, risks, study notes: depends on subtarget feature bits, register classes like `GPRPairRegClass`, and custom nodes produced by lowering; the densest logic is inline asm rewriting, which rewires glue and register operands to force paired GPR allocation for some 64-bit `%r` uses.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.cpp`
- Purpose: main target-lowering implementation from LLVM IR DAG nodes to CSKY-specific DAG/machine patterns, including legality setup, calling convention handling, address materialization, TLS, varargs, returns, and custom pseudo expansion.
- Important symbols/configuration: constructor configures operation actions by subtarget (`hasE2`, `has2E3`, hard-float variants); call/return lowering uses `CCAssignFnForCall` / `CCAssignFnForReturn`, `unpack64`, `LowerFormalArguments`, `LowerCall`, and `LowerReturn`; address lowering funnels through `getAddr`, target constant-pool wrappers, `LowerGlobalAddress`, `LowerConstantPool`, and TLS helpers `getStaticTLSAddr` / `getDynamicTLSAddr`.
- Integration, risks, study notes: tightly coupled to `CSKYConstantPoolValue`, `CSKYMachineFunctionInfo` PIC label allocation, calling-convention TableGen output, and later constant-island handling; key study areas are f64-on-i32-pair ABI paths, `emitSelectPseudo` CFG expansion for select pseudos, PIC/GOT/TLS relocation construction, and the fact that tail-call optimization is currently disabled.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.h`
- Purpose: declares the lowering surface for `CSKYTargetLowering`, including custom DAG lowering, call/return lowering, inline asm constraints, and target-specific address builders.
- Important symbols/configuration: the central helper is templated `getAddr`, which builds `CSKYISD::LOAD_ADDR` plus GOT adjustment/load depending on PIC/local/call state; the header also exposes the overload set for target nodes and target constant-pool values for globals, externals, jump tables, block addresses, and ordinary constpool entries.
- Integration, risks, study notes: this header is the map for where addressing, TLS, ABI, and inline-asm policy live; understanding `getAddr` is especially useful because it explains why constant-pool values and `GLOBAL_OFFSET_TABLE` materialization appear throughout the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrAlias.td`
- Purpose: defines textual assembler aliases for common mnemonics and pseudo/relocation-backed spellings, especially around branches and constant-pool loads.
- Important symbols/configuration: aliases cover `nop`, `bsr`, `grs`, `jbsr`, 16-bit `jbr/jbt/jbf`, `lrw`, `jsri`, and `jmpi`; multiple aliases select between pseudo symbol forms (`PseudoLRW*`, `PseudoJSRI32`, `PseudoJMPI32`) and constpool-symbol forms (`LRW*`, `JSRI32`, `JMPI32`).
- Integration, risks, study notes: these aliases are the assembly-facing layer over instruction/operand classes defined elsewhere, so operand-type distinctions like `bare_symbol` vs `constpool_symbol` matter; ambiguity is controlled by predicates such as `iHasE2` and by operand-class matching.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats.td`
- Purpose: foundational TableGen encoding definitions for most 32-bit CSKY instructions, plus the address-mode taxonomy recorded into `TSFlags`.
- Important symbols/configuration: `AddrMode*` values feed `CSKYInst` via `TSFlags{4-0}`, `CSKYPseudo` marks codegen-only pseudos, and the rest of the file builds reusable encoding classes such as `J`, `I_12`, `I_LD`, `I_ST`, `R_YXZ`, `R_XZ`, `R_YX`, and many specialized format families.
- Integration, risks, study notes: downstream C++ relies on these exact address-mode bits for stack-offset limit estimation and other mode checks, so format changes ripple into non-TableGen logic; this file is the primary reference for how printed operands, operand order, instruction size, and encoding fields line up.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats16Instr.td`
- Purpose: defines the 16-bit instruction-format families used by compact/non-E2 encodings.
- Important symbols/configuration: core classes include `J16`, `J16_B`, `R16_*` arithmetic/compare/jump forms, immediate forms like `I16_Z_8`, `I16_SP_IMM7`, `I16_XZ_IMM5`, load/store forms `I16_XZ_LDST` and `I16_ZSP_LDST`, and Java-specific `I16_BPushPop`.
- Integration, risks, study notes: register classes (`mGPR`, `sGPR`, `GPRSP`) and tiny immediate/offset fields are critical constraints that surface later in frame lowering, immediate materialization, and branch reach; when studying compressed codegen behavior, this file is the first stop.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF1.td`
- Purpose: TableGen format library for FPUv2 (“Float1.0”) instructions and memory operands.
- Important symbols/configuration: `CSKYFP1Inst` requires `HasFPUv2_SF`; reusable classes cover unary/binary FP ALU ops, comparisons, accumulator forms, register-transfer/conversion ops, and memory addressing families like `F_I8_XY_MEM`, `F_XYZ_MEM`, with helper operands `Mem8SL2` and `FRRS`.
- Integration, risks, study notes: this file uses 4-bit FP register fields and separate v2 single/double register classes, matching the spill/load and inline-asm logic in C++; important to track multiclasses like `FT_XYZ`, `FT_XYAI_LD/ST`, and the predicate layering for double-float support.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF2.td`
- Purpose: TableGen format library for FPUv3 (“Float2.0”) instructions.
- Important symbols/configuration: `CSKYInstF2` sets `HasFPUv3_SF` and decoder namespace `FPUV3`; the file defines `F2_XYZ` ALU forms, rounding-mode families `F2_XZ_RM`, compare forms, immediate/register addressing load-store formats, load/store-multiple encodings, conditional FP ops, and `F2_LRW`.
- Integration, risks, study notes: unlike F1, this encoding uses 5-bit FP registers and a distinct decoder namespace, so it maps to different register classes and spill opcodes in C++; compare this file directly with F1 to understand v2/v3 backend divergence.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.cpp`
- Purpose: implements `TargetInstrInfo` behavior for branches, copies, constant materialization, stack-slot accesses, global-base setup, and instruction sizing.
- Important symbols: `analyzeBranch` / `insertBranch` / `removeBranch` / `reverseBranchCondition` provide branch-structure reasoning, `movImm` expands 32-bit constants differently for E2 vs non-E2, `storeRegToStackSlot` / `loadRegFromStackSlot` choose GPR/FPR/carry spill ops, `copyPhysReg` handles cross-class moves including carry-flag transfers, and `getGlobalBaseReg` materializes `_GLOBAL_OFFSET_TABLE_` through a constant-pool load into `R28`.
- Integration, risks, study notes: this file is consumed by frame lowering, constant-island sizing, and generic branch-folding infrastructure; high-value details are `getInstSizeInBytes` special cases for `CONSTPOOL_ENTRY`, `PseudoTLSLA32`, inline asm, and carry spill pseudos, plus non-E2 copy/carry paths that depend on restricted low-register availability.

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.h`
- Purpose: declares the CSKY instruction-info API surface used by the rest of the backend.
- Important symbols/configuration: exposed overrides cover stack-slot recognition, spill/load emission, physical-register copying, branch insertion/removal/analysis, condition reversal, destination-block extraction, and instruction sizing; target-specific helpers are `getGlobalBaseReg` and `movImm`.
- Integration, risks, study notes: this header shows which backend subsystems rely on `CSKYInstrInfo` rather than directly pattern-matching opcodes; when tracing a frame, branch, or PIC-materialization issue, most paths eventually come through one of these declarations.
