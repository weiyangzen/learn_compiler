## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.h`
Purpose: declares `SystemZTargetLowering`, the central SelectionDAG lowering interface for the SystemZ backend. It defines target-specific legalization, call/return lowering, inline asm handling, atomic lowering, custom inserters, DAG combines, and ABI-sensitive register/value splitting.

Important symbols/configuration: `SystemZICMP::{Any, UnsignedOnly, SignedOnly}` classifies integer compare flavor requirements. `SystemZTargetLowering` overrides a wide surface of `TargetLowering`, including vector legalization (`getPreferredVectorAction` widens most subvectors, but scalarizes/splits `f16` vectors), calling-convention breakdown, immediate legality, addressing-mode checks, tail-call decisions, known-bits/sign-bit reasoning, atomic extension modes, Swift error support, and stack probing. The private section is organized as lowering helpers (`lower*`), combine helpers (`combine*`), and custom MI emitters (`emit*`). `SystemZVectorConstantInfo` analyzes 128-bit vector constants for legal encodings.

Dependencies: directly depends on `SystemZ.h`, `SystemZInstrInfo.h`, `MachineBasicBlock`, `SelectionDAG`, `TargetLowering`, and standard `std::optional`. The API shape shows integration with LLVM DAG types (`SDValue`, `EVT`, `MVT`, `ISD`), machine IR (`MachineInstr`, `MachineFunction`), and ABI/calling-convention infrastructure.

Integration role: this header is the contract between generic LLVM legalization/isel and SystemZ-specific lowering logic implemented elsewhere. It sits at the boundary where IR operations become SystemZ DAG nodes, libcalls, custom pseudos, or post-isel machine basic block expansions. Inline asm constraint handling and EH/stack guard hooks also make it backend ABI glue.

Risks: this file is declaration-heavy, so behavior must be verified in the `.cpp`; several methods are explicitly ABI- or feature-sensitive (`LowerFormalArguments`, `LowerCall`, `LowerReturn`, vector calling-convention helpers, tail-call logic, `getRegisterByName`). The mutable `IsInternalCache` introduces statefulness inside an otherwise query-like interface. FP/vector/f128 handling clearly branches on subtarget features, so small rule changes can ripple into calling convention and legalization behavior.

Study notes: start with `LowerOperation`, `EmitInstrWithCustomInserter`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, and `PerformDAGCombine`, then map private `lower*` and `emit*` helpers back to the public overrides. `SystemZVectorConstantInfo` is worth following separately because it encodes backend-specific constant materialization constraints.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrBuilder.h`
Purpose: provides a tiny SystemZ-specific `BuildMI` helper, `addFrameReference`, for attaching a frame-indexed BDX memory operand plus matching `MachineMemOperand`.

Important symbols/configuration: `addFrameReference(const MachineInstrBuilder&, int FI)` inspects the built instruction’s `MCInstrDesc`, derives `MOLoad`/`MOStore` flags from `mayLoad()` and `mayStore()`, creates fixed-stack pointer info via `MachinePointerInfo::getFixedStack`, and appends operands in SystemZ memory-reference order: frame index, immediate offset, base/index register `0`, and the MMO. `Offset` is initialized to `0` and passed through unchanged.

Dependencies: uses `MachineFrameInfo`, `MachineInstrBuilder`, and `MachineMemOperand`, plus the instruction descriptor and parent `MachineFunction` context reached through the partially built `MachineInstr`.

Integration role: this is a convenience layer for backend code that emits frame accesses and wants the correct SystemZ operand shape and memory metadata without repeating boilerplate. It matters for later alias analysis, scheduling, and frame-index elimination.

Risks: the helper assumes the target instruction expects this exact BDX operand layout and that stack references start with zero displacement here. Memory flags are inferred only from `mayLoad`/`mayStore`, so any finer-grained semantics must come from elsewhere. Because it is `static inline` in a header, misuse propagates widely and silently.

Study notes: inspect call sites to see which opcodes use this helper and how frame indices are later rewritten. Compare its operand sequence against SystemZ addressing forms in the TableGen files.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrDFP.td`
Purpose: defines SystemZ decimal floating-point instruction encodings in TableGen. The file explicitly says these are currently for assembler/disassembler support, not active code generation, unless LLVM later gains `_Decimal*` type support.

Important symbols/configuration: instructions are grouped by move, conversion, unary arithmetic, binary arithmetic, and comparisons. Feature gates include `FeatureFPExtension`, `FeatureDFPZonedConversion`, and `FeatureDFPPackedConversion`. The file models architectural side effects with `Uses = [FPC]`, `Defs = [CC]`, and for `PFPO`, explicit fixed-register defs/uses (`R1L`, `F0Q`, `R0L`, `F4Q`). Representative definitions include `LTDTR`/`LTXTR`, integer/packed/zoned conversions (`CDGTR`, `CLGDTR`, `CDZT`, `CPDT`), arithmetic (`ADTR`, `MDTR`, `QADTR`), and comparisons/tests (`CDTR`, `KDTR`, `TDCXT`, `TDGXT`).

Dependencies: relies on many backend TableGen multiclasses/helpers such as `UnaryRRE`, `BinaryRRFd`, `TernaryRRFe`, `BinaryRSL`, `StoreBinaryRSL`, `BinaryRXF`, `CompareRRE`, and `TestRXE`, plus register classes like `FP64`, `FP128`, `GR32`, `GR64`, `GR128`.

Integration role: this is primarily declarative ISA coverage for SystemZ decimal FP in MC layer generation. It ensures the assembler/disassembler and opcode tables know about DFP instructions even though normal LLVM IR lowering does not target them here.

Risks: because codegen does not currently exercise these definitions, drift between architectural descriptions and real lowering support is possible. Availability is fragmented by feature predicates, so subtarget feature mismatches would change instruction surface area. CC/FPC annotations are semantically important for correctness and must stay aligned with the architecture.

Study notes: treat this as ISA inventory rather than active lowering logic. It is useful to compare the DFP instruction taxonomy and feature gating against the binary FP file to see which modeling patterns are shared and which are DFP-specific.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrFP.td`
Purpose: defines the main SystemZ binary floating-point instruction set and selection patterns used by LLVM codegen, including moves, loads/stores, conversions, arithmetic, comparisons, FP control-register operations, and peephole patterns.

Important symbols/configuration: the file mixes raw instruction defs with pattern-based lowering. Key predicates are `FeatureVector`, `FeatureNoVectorEnhancements1`, `FeatureVectorEnhancements1`, and `FeatureFPExtension`. It distinguishes CC-setting forms from generic non-CC forms for unary ops (`LC*BR` vs `LCDFR`, `LP*BR` vs `LPDFR`, `LN*BR` vs `LNDFR`), uses compare-zero pseudos with custom inserters (`LTEBRCompare_Pseudo`, etc.), defines pseudo load/store for `FP128` (`LX`, `STX`) that split after register allocation, and encodes many direct DAG patterns for conversions and rounding modes (`any_fp_to_sint`, `any_fnearbyint`, `any_ffloor`, `any_froundeven`, etc.).

Dependencies: relies heavily on target TableGen infrastructure such as `SelectWrapper`, `CondStores`, `MVCLoadStore`, `UnaryRXPair`, `BinaryRXEAndPseudo`, `TernaryRXFAndPseudo`, `CompareRRE`, `TestRXE`, and many target-specific pattern fragments (`z_any_fadd_noreassoc`, `z_strict_fcmps`, `z_tdc`). Register classes span scalar FP (`FP16/32/64/128`), vector FP (`VR32/64/128`), and integer GPR classes.

Integration role: this file is a major part of SystemZ instruction selection for floating-point IR. It maps generic LLVM DAG nodes and constrained FP semantics onto concrete SystemZ opcodes, models feature-dependent `f128` placement, and provides pseudos/peepholes that later backend passes or post-RA splitting complete.

Risks: correctness depends on subtle semantic distinctions: whether an opcode sets `CC`, whether it may raise FP exceptions, and whether vector enhancements change the physical representation of `f128`. Several comments signal backend assumptions outside this file, especially that generic unary ops are preferred initially and `SystemZElimCompare` may later rewrite them. The pseudo-based `FP128` load/store and compare-zero lowering also mean later passes are mandatory for full materialization.

Study notes: follow three threads when reading this file: direct IR pattern lowering (`Pat<...>`), feature-conditioned `f128` handling, and pseudos that are intentionally incomplete at definition time. The rounding/conversion section is especially dense and encodes many semantic choices in immediate modifier values.
