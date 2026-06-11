## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.cpp`
- Purpose: main SelectionDAG lowering implementation for the M68k backend. It defines legal/expand/custom actions, ABI lowering for calls/returns/varargs, target-specific address/TLS lowering, condition-code materialization, select/branch lowering, dynamic alloca, and late DAG combines.
- Important symbols/configuration: `M68kTargetLowering` constructor sets register classes, boolean representation (`ZeroOrNegativeOneBooleanContent`), atomic support limits, PIC/TLS behavior, and many `setOperationAction` rules. Key entry points are `LowerCall`, `LowerFormalArguments`, `LowerReturn`, `LowerOperation`, `PerformDAGCombine`, and `EmitInstrWithCustomInserter`.
- Dependencies: tightly coupled to `M68kSubtarget`, `M68kMachineFunctionInfo`, generated calling-convention helpers from `M68kGenCallingConv.inc`, `M68kInstrInfo`, and the target-specific DAG opcodes/patterns emitted by the `.td` files. Many lowering decisions explicitly branch on subtarget features like `atLeastM68020()` and ELF/PIC/TLS models.
- Integration role: this is the semantic bridge between generic LLVM IR/SelectionDAG nodes and the machine patterns in `M68kInstr*.td`. It emits target DAG nodes such as `M68kISD::CALL`, `RET`, `TC_RETURN`, `SETCC`, `CMOV`, `BTST`, `Wrapper`, `WrapperPC`, and atomic/TLS forms that TableGen patterns later select.
- Risks: tail-call support is intentionally incomplete (`canGuaranteeTCO` always `false`, multiple `FIXME`/`TODO`s), segmented-stack alloca lowering is unreachable, atomics rely on libcalls or CAS depending on subtarget, and several comments marked `???` indicate unsettled reasoning in return/sret and forwarded vararg handling. Big-endian stack-slot adjustments for small integers are manual and easy to regress.
- Study notes: read in this order for architecture flow: constructor legality setup; call/return lowering; `LowerSETCC`/`LowerSELECT`/`LowerBRCOND`; symbol/TLS lowering; custom inserter for `CMOV`; DAG-combine helpers. The BTST optimizations and CCR reuse logic explain many of the bit/control patterns in later `.td` files.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelLowering.h`
- Purpose: declaration surface for the M68k `TargetLowering` subclass and related target ABI helpers.
- Important symbols/configuration: declares all custom lowering hooks, call/return lowering, TLS helpers, select/compare emitters, tail-call eligibility checks, and custom-inserter expansion. `convertSelectOfConstantsToMath()` is forced `true`, and `isOffsetFoldingLegal()` is overridden to always `false`.
- Dependencies: exposes interfaces used by generic LLVM codegen while depending on M68k-specific types like `M68kSubtarget`, `M68kTargetMachine`, `M68kMachineFunctionInfo`, and target DAG nodes defined elsewhere.
- Integration role: serves as the contract between generic SelectionDAG infrastructure and the implementation in `M68kISelLowering.cpp`; also documents which lowering problems are expected to be solved by target code rather than generic legalization.
- Risks: disabling global-address offset folding pushes more work onto instruction selection and pattern coverage; the header shows a large custom surface area, so changes in ABI/legalization rules can ripple broadly.
- Study notes: use this file as the index of backend lowering responsibilities; the private helper list maps almost one-to-one to the major code blocks in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrArithmetic.td`
- Purpose: TableGen description of integer arithmetic, compare, extend, div/mul, negate/not, and floating arithmetic instructions, plus a large amount of DAG pattern glue.
- Important symbols/configuration: core multiclasses are `MxBiArOp_DF`, `MxBiArOp_AF`, `MxBiArOp_RFF`, `MxCmp_*`, `MxDiMuOp*`, `MxExt`, `MxFUnaryOp`, and `MxFBinaryOp`. CCR-producing forms are modeled explicitly, and address-register arithmetic is split out because it does not produce CCR.
- Dependencies: relies on shared M68k TableGen infrastructure such as `MxType*`, `MxEncAddrMode_*`, `MxInst`, target SDNodes like `MxAdd`, `MxSub`, `MxSMul`, `MxUMul`, and architectural registers `CCR`, `FPS`, `FPC`. Floating-point instructions are gated by `AtLeastM68881` or `AtLeastM68040`.
- Integration role: these definitions are the machine-side realization of many custom DAG nodes emitted from `M68kISelLowering.cpp`, especially arithmetic nodes that return both value and CCR. The patterns also cover legalization tricks for narrow div/mul, immediate casting, and `sext_inreg`/`mulhs`/`mulhu`.
- Risks: status comments show partial backend maturity; several places use `Pattern = [(null_frag)]`, indicating encode-only instructions or manual selection paths. There are FIXME notes around memory forms consuming CCR, and many narrow-width ops are synthesized through wider-register sequences, which makes correctness dependent on subregister handling.
- Study notes: focus first on the `ADD`/`SUB`/`ADDX`/`SUBX` families and `CMP`, since those line up directly with the lowering file’s CCR logic. Then read the div/mul patterns to understand why the lowering legalizes some widths but punts others to libcalls.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrAtomics.td`
- Purpose: TableGen patterns for atomic loads/stores and CAS-based compare-and-swap instructions.
- Important symbols/configuration: generic `atomic_load_*` and `atomic_store_*` are mapped to ordinary `MOV` forms for several addressing modes. `CAS*` instruction classes (`MxCASARIOp`, `MxCASARIDOp`, `MxCASARIIOp`, `MxCASALOp`) are emitted only under `AtLeastM68020`.
- Dependencies: depends on generic atomic SDPatternOperator names, M68k memory/register operand classes, and move instructions defined in `M68kInstrData.td`.
- Integration role: matches the lowering policy in `M68kISelLowering.cpp`, where plain atomic loads/stores are legal enough to become moves, while compare-and-swap is legal only on newer subtargets and other RMW operations are expanded or lowered via libcalls/CmpXChg paths.
- Risks: only CAS has explicit instruction coverage here; there is no native RMW family in this file, so atomic completeness depends heavily on the lowering/libcall strategy. Addressing-mode coverage is selective, and absolute/memory-mode differences matter for pattern reachability.
- Study notes: read this together with `setOperationAction` and `shouldExpandAtomicRMWInIR()` in the lowering file; the file is small because most atomic policy lives outside TableGen.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBits.td`
- Purpose: encodes bit-manipulation instructions `BCHG`, `BCLR`, `BSET`, and `BTST`, with codegen patterns primarily for `BTST`.
- Important symbols/configuration: `MxBITEnc_R` and `MxBITEnc_I` define register/immediate encodings; multiclass `MxBIT` generates register and memory variants. `BTST` gets explicit DAG patterns through `MxBITPatR` and `MxBITPatM`.
- Dependencies: depends on shared operand/address-mode encodings and the target SDNode `MxBtst`. Uses `CCR` side effects, which is why the lowering file can model BTST as a condition-producing node.
- Integration role: this file backs the `LowerToBTST`, `LowerSETCC`, `LowerSELECT`, and `LowerBRCOND` optimizations in `M68kISelLowering.cpp`; those routines try hard to canonicalize masked/shifted tests into `M68kISD::BTST`.
- Risks: only `BTST` has visible selection patterns here; the write-modifying bit ops are encoded but not obviously tied to generic IR nodes in this excerpt. Register bit operations are 32-bit-only, while memory bit operations are 8-bit-only, so legalization must respect those architectural limits.
- Study notes: if you want to understand why many zero/nonzero tests become bit tests, pair this file with `LowerAndToBTST` and `LowerTruncateToBTST` in the lowering implementation.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBuilder.h`
- Purpose: small C++ helper layer for building M68k machine instructions, especially stack/frame memory operands.
- Important symbols/configuration: `addOffset`, `addRegIndirectWithDisp`, `addFrameReference`, and `addMemOperand`. The latter two synthesize `MachineMemOperand`s using fixed-stack `MachinePointerInfo`, object size, and alignment from `MachineFrameInfo`.
- Dependencies: uses `MachineInstrBuilder`, `MachineFunction`, `MachineFrameInfo`, `MCInstrDesc`, and `MachineMemOperand`. Assumes the instruction already belongs to a basic block/function when querying parents.
- Integration role: provides convenient, typed helpers for post-isel / frame-lowering / pseudo-expansion code that needs to add M68k-style memory operands and memory side-effect metadata correctly.
- Risks: `addFrameReference` and `addMemOperand` duplicate almost the same MMO construction logic, so any future change to memory flags or pointer info must stay synchronized. Misuse before instruction insertion would break because parent links are dereferenced immediately.
- Study notes: this is utility code, not policy. It matters most when tracing how pseudo instructions or frame accesses become fully annotated machine instructions.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrCompiler.td`
- Purpose: compiler-only pseudos and selection patterns that glue target DAG nodes to simpler machine instructions or later custom expansion.
- Important symbols/configuration: wrapper-node patterns for `MxWrapper`/`MxWrapperPC`; `CMOV*` pseudos with `usesCustomInserter = 1`; `ADJCALLSTACKDOWN/UP`; tail-call pseudos `TCRETURN*`/`TAILJMP*`; and segmented-stack pseudo `SALLOCA`.
- Dependencies: depends on target DAG nodes emitted by lowering (`MxCmov`, `MxCallSeqStart`, `MxTCRet`, `MxSegAlloca`) plus move/add instructions from other `.td` files. Tail-call patterns are gated by `IsNotPIC` or address form.
- Integration role: this is the handoff point between custom lowering and later machine-level expansion. `CMOV` is expanded by `EmitLoweredSelect`, call-sequence pseudos frame the stack protocol, and wrapper nodes make symbol addresses selectable as ordinary move/lea/add instructions.
- Risks: PIC tail-call support is explicitly limited; `SALLOCA` depends on a custom inserter path that is unreachable for segmented stacks in the lowering implementation shown. Wrapper patterns are central for symbol materialization, so relocation-mode mismatches would surface here.
- Study notes: read this file after understanding the custom nodes created in `M68kISelLowering.cpp`; most of the names line up directly.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrControl.td`
- Purpose: TableGen definitions for control flow and condition handling: `NOP`, `Scc`, jumps, conditional/unconditional branches, calls, tail-call pseudos, returns, carry-materialization pseudos, and trap/breakpoint instructions.
- Important symbols/configuration: `MxEncCondOp` maps M68k condition codes; `MxSccR/M` materialize boolean bytes from `CCR`; `MxBcc`/`MxBra`/`MxBsr` encode PC-relative branches with 8/16/32-bit displacement forms; `MxCall` covers `jsr`; `RET`/`TCRETURN*`/`TAILJMP*` model return and tail-call endpoints.
- Dependencies: consumes target DAG nodes like `MxBrCond`, `MxCall`, `MxRet`, and `MxSetCC_C`; depends on `CCR`, `SP`, predicate flags like `AtLeastM68020`, `IsPIC`, `IsNotPIC`, and addressing-mode operand classes.
- Integration role: this file is the machine target for the lowering file’s condition-code-centric branch/select model. `SETCC_C` pseudos are especially important for carry-bit materialization used by `LowerSETCCCARRY` and some select/branch optimizations.
- Risks: status comments still mark some control-flow features incomplete; there are FIXME comments around pseudo-vs-pattern implementation for `SETCS_C*`. Tail-call and PIC support are constrained, and branch-width selection depends on later relaxation/encoding choices.
- Study notes: use this with `TranslateM68kCC`, `EmitCmp`, `EmitTest`, and `EmitLoweredSelect` from the lowering file; together they explain how generic comparisons become CCR-producing ops plus `Bcc`/`Scc`/PHI diamonds.

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrData.td`
- Purpose: TableGen definitions for data movement and frame-related instructions: `MOVE`, `MOVEQ`, `MOVEM`, CCR/SR moves, `LEA`, `LINK`/`UNLK`, stack pseudos, integer extend/truncate pseudos/patterns, and floating-point moves.
- Important symbols/configuration: `MxMoveEncoding` plus `MxMoveOperandEncodings` generate the wide addressing-mode matrix for move instructions. Important pseudos include `MOVI*`, `MOVSXd*`, `MOVZXd*`, `MOVXd*`, `PUSH*`, `POP*`, and `MOVM*_P`. `MxMoveSupportedAMs` defines the addressed mode set reused across many variants.
- Dependencies: depends heavily on shared type/operand/address-mode abstractions and on custom load/store patfrags like `Mxstoreloadi*_safe`. Floating move pieces use `FPS`, `FPC`, and special FP system-register bundles.
- Integration role: this file underpins most ordinary load/store/register-copy behavior and many legalization fallbacks. It is also how wrapper/global-address nodes, extension loads, MOVEM spills/restores, and FP register transfers eventually become real instructions.
- Risks: immediate-to-register moves intentionally go through pseudos and post-RA expansion, so correctness depends on later passes. MOVEM also relies on pseudo expansion because mask encoding needs physical registers. Safe memory-to-memory patterns exist specifically to reject unsafe chains, which hints at fragile interactions with call sequences or side-effecting loads.
- Study notes: start with `MOVE` and the pseudo move families, then the extend/truncate patterns, then `MOVEM` and CCR/SR transfer instructions. This file is the main “plumbing” layer beneath arithmetic/control lowering.
