## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZOperators.td`

- Purpose: declares SystemZ SelectionDAG surface area for TableGen: type profiles (`SDT_*`), target/custom DAG nodes (`z_*`), and reusable pattern fragments (`PatFrag`, `PatFrags`, helper classes) used by instruction selection.
- Important symbols/configuration: `SDT_Z*` profiles encode operand/result shapes for calls, comparisons, atomics, string ops, vector ops, and transactional execution; node defs map either LLVM generic opcodes (`ISD::*`) or `SystemZISD::*` to typed DAG nodes; `let IsStrictFP = true` blocks provide strict-FP scalar/vector variants.
- Dependencies: relies on LLVM TableGen DAG typing/pattern machinery, generic `ISD` nodes, target enum names such as `SystemZISD::CALL`, condition-code glue operand `CC`, and helper C++ predicates referenced inside `PatFrag` bodies like `storeLoadIsAligned`, `getLoadExtType`, `storeLoadCanUseMVC`, `shouldSelectForReassoc`.
- Integration role: this is the semantic bridge between IR/legalized DAGs and concrete SystemZ instructions. Later `.td` pattern files match against these fragments, while backend C++ lowering code must emit the exact node names and operand conventions defined here.
- Risks: many nodes depend on precise operand ordering and implicit CC/glue conventions (`z_br_ccmask_1`, `z_select_ccmask_1`, carry/overflow nodes, atomic wrappers). Small type-profile mistakes can silently break pattern matching or produce invalid legalization paths, especially for untyped `GR128`/`i128`, strict-FP chaining, and vector element index widths fixed to `i32`.
- Study notes: read in three passes: scalar control-flow/call nodes, memory/atomic/string nodes, then vector nodes/fragments. The fragment classes near the end are especially important because they encode canonical DAG shapes the rest of the backend expects, including MVC/block-op peepholes, sign/zero-extension variants, and vector load/store insertion forms.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPatterns.td`

- Purpose: provides higher-level reusable pattern templates (`multiclass`/`class`) that convert common SystemZ instruction idioms into concise TableGen pattern definitions.
- Important symbols/configuration: `SXU`, `SXB`, `ZXB` cover 32-to-64 sign/zero-extended register forms; `RMWI`/`RMWIByte` model byte-sized read-modify-write memory ops; `InsertMem` models insertion via memory loads; `StoreGR64*` and `CondStores64` handle low-32-bit stores and conditional store sequences; `MVCLoadStore`, `BinaryLoadStore`, `BlockLoadStore` encapsulate block-memory peepholes; `CompareZeroFP`, `BinaryRRWithType`, `FPConversion`, `FPMinMax` abstract frequent scalar/vector patterns.
- Dependencies: directly consumes fragments and register classes defined elsewhere, especially `SystemZOperators.td` (`z_anyextloadi8`, `mvc_store`, `block_and1`, `z_select_ccmask`, `z_any_fcmp`) and target register/addressing abstractions (`GR32`, `GR64`, `subreg_l32`, `bdaddr12only`, `pcrel32`, `TypedReg`).
- Integration role: this file is not a standalone instruction map; it is a pattern-factory layer used by instruction-definition files to avoid repeating tricky operand-shape logic and special addressing/masking cases.
- Risks: templates bake in assumptions about subregister extraction, immediate width coercion (`UIMM8`, `imm32zx4`), and store/load shapes. Misuse can generate legal-looking but semantically wrong patterns, especially for commuted store/select forms and block-peephole memory alias assumptions.
- Study notes: useful to understand backend style rather than target semantics. When reading instruction files, resolve these templates mentally back into explicit `Pat<...>` rules so you can see the exact DAG shape being matched.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZPostRewrite.cpp`

- Purpose: a post-register-allocation `MachineFunctionPass` that replaces remaining SystemZ pseudos before later passes like copy propagation can alter register relationships the pseudos rely on.
- Important symbols/configuration: `SystemZPostRewrite`, `selectMI`, `selectMBB`, `selectLOCRMux`, `selectSELRMux`, `expandCondMove`; statistics `MemFoldCopies` and `LOCRMuxJumps`; pass registration name `"systemz-post-rewrite"`.
- Dependencies: uses `SystemZInstrInfo` for opcode lookup/commuting, `SystemZ::getTargetMemOpcode`, `SystemZ::isHighReg`, `LivePhysRegs`, `MachineInstrBuilder`, CFG mutation APIs on `MachineBasicBlock`, and debug-value substitution via `substituteDebugValuesForInst`.
- Integration role: finalizes pseudo selection after physreg assignment, especially for memory-fold pseudos and mixed high/low 32-bit conditional move pseudos (`LOCRMux`, `SELRMux`). It may rewrite a pseudo either into a real opcode or into an explicit branch/copy CFG sequence.
- Risks: correctness depends on 32-bit high-vs-low register bank constraints. `expandCondMove` splits blocks, transfers successors, reconstructs live-ins, and inverts the branch mask with `CCMask ^ CCValid`; any mismatch here can create CFG/liveness/debug-info bugs. `selectSELRMux` also has a rare same-source-register fast path to avoid bad kill-flag behavior after machine CSE/CP.
- Study notes: the key design point is “late lowering because register allocation decides high vs low halves.” Read `selectSELRMux` carefully; it shows how the backend tries to salvage direct conditional-move opcodes by inserting copies before falling back to CFG expansion.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZProcessors.td`

- Purpose: declares named processor models/aliases exposed to LLVM users for `-mcpu=` style selection.
- Important symbols/configuration: `ProcessorModel<name, SchedModel, FeatureList>` entries for `generic`, `arch8`/`z10`, `arch9`/`z196`, through `arch15`/`z17`; each pair maps architecture-level aliases and machine-brand aliases to the same scheduling model and feature list.
- Dependencies: depends on scheduling models like `Z196Model`, `Z13Model`, `Z17Model` and feature list records such as `Arch11SupportedFeatures.List`, all defined elsewhere in the backend.
- Integration role: ties front-end CPU names to backend feature enablement and scheduler selection, including the aliasing policy documented in the file header.
- Risks: this file is small but user-facing. Wrong aliasing or feature-list association would change generated code for `-mcpu=` selections across the toolchain. `generic` explicitly uses `NoSchedModel`, so performance tuning is intentionally weaker there.
- Study notes: treat it as the public CPU-name registry for SystemZ. The comments explain the compatibility policy: LLVM tracks both architecture edition names and common machine names.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.cpp`

- Purpose: implements SystemZ register-allocation, calling-convention, reserved-register, frame-index elimination, and copy-coalescing behavior on top of generated register metadata.
- Important symbols/configuration: helper `getRC32` classifies ambiguous `GRX32` operands into low/high 32-bit subclasses; `addHints` reorders hints while preserving copy hints; `getRegAllocationHints` biases allocation for two-address ops, `LOCRMux`/`SELRMux`, and some `CHIMux`/`CFIMux` patterns; calling-convention helpers dispatch through `SystemZCallingConventionRegisters`; `eliminateFrameIndex` rewrites FI operands with range-aware opcode substitution or scratch-register anchor generation; `shouldCoalesce` guards risky GR128 subreg coalescing.
- Dependencies: `SystemZInstrInfo`, `SystemZSubtarget`, generated `SystemZGenRegisterInfo.inc`, `VirtRegMap`, `LiveIntervals`, `MachineRegisterInfo`, `TargetFrameLowering`, `DIExpression`, and many backend-specific opcode/register-class helpers (`getOpcodeForOffset`, `loadImmediate`, `SystemZII::HasIndex`).
- Integration role: central policy layer between generic LLVM codegen and SystemZ ABI/register constraints. It mediates ELF vs XPLINK callee-saved masks, register reservation, stack/frame addressing materialization, and RA heuristics needed for SystemZ’s split 32-bit register halves and paired 128-bit registers.
- Risks: several paths are subtle. Hinting for `LOCRMux`/`SELRMux` intentionally constrains RA to avoid later jump-sequence expansion; that can trade spills for code shape. `eliminateFrameIndex` must keep offsets legal across multiple addressing forms and preserve debug info. `shouldCoalesce` uses heuristic limits on GR128 interference; tuning errors can cause register pressure explosions or missed optimizations.
- Study notes: this is one of the more behavior-heavy backend files. Focus first on `getRegAllocationHints`, then `eliminateFrameIndex`, then `shouldCoalesce`; those functions explain most target-specific RA pain points.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.h`

- Purpose: declares SystemZ register-info interfaces, calling-convention register-policy abstractions, and a few inline helpers used across the backend.
- Important symbols/configuration: `SystemZ::even128`/`odd128` map GR128 halves to 32/64-bit subregs; `SystemZ::isHighReg` distinguishes high vs low 32-bit GPR halves; abstract `SystemZCallingConventionRegisters` defines ABI-specific register queries; concrete `SystemZXPLINK64Registers` and `SystemZELFRegisters` encode ABI register choices and frame-size/bias constants; `SystemZRegisterInfo` overrides LLVM TRI hooks like `getPointerRegClass`, `getRegAllocationHints`, `eliminateFrameIndex`, `shouldCoalesce`, and preservation queries.
- Dependencies: includes `SystemZ.h`, `TargetFrameLowering.h`, `TargetRegisterInfo.h`, and generated `SystemZGenRegisterInfo.inc`. Uses backend constants like `SystemZMC::ELFCallFrameSize`, register enums, and LLVM codegen types.
- Integration role: the header defines the ABI and register-allocation contracts that the `.cpp` implementation fulfills. The explicit calling-convention strategy object split is notable: subtargets choose a register-policy object instead of hardcoding ELF/XPLINK logic everywhere.
- Risks: inline `isHighReg` asserts if called on a non-`GR32`/`GRH32` reg, so callers must already know operand class. The ABI classes expose mutating/non-const getter style for fixed registers and frame parameters; changes here ripple widely through frame lowering and call lowering.
- Study notes: the most important conceptual detail is that ABI-specific “special registers” are abstracted behind `SystemZCallingConventionRegisters`. That explains why the `.cpp` frequently asks the subtarget for a register-policy object before choosing FP/SP/save masks.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.td`

- Purpose: defines SystemZ physical registers, subregister indices, register classes, allocation orders, operand wrappers, and typed register aliases for TableGen-generated register info.
- Important symbols/configuration: subregs `subreg_l32`, `subreg_h32`, `subreg_l64`, `subreg_h64`, composed subregs `subreg_lh32`/`subreg_ll32`; generic `SystemZRegClass` multiclass adds parser/renderer and XPLINK alternate allocation orders; GPR hierarchy (`GPR32`, `GPR64`, `GPR128`) with register defs `R*L/H/D/Q`; register classes `GR32`, `GRH32`, `GR64`, `GRX32`, `GR128`, `ADDR32/64/128`; FPR/VR definitions and classes (`FP16/32/64/128`, `VR16/32/64/128`, `VF128`); special classes `CCR`, `FPCRegs`, `AR32`, `CR64`; `TypedReg` records simplify instruction defs.
- Dependencies: feeds generated files like `SystemZGenRegisterInfo.inc` and is consumed by instruction/pattern/scheduling TableGen sources. Depends on subtarget query `S.isTargetXPLINK64()` for alternate allocation order selection and on hardware-mode-specific `RegInfoByHwMode`.
- Integration role: this is the structural register model for the whole target. It defines aliasing/subregister topology, allocatability, ABI-relevant ordering, DWARF numbering, and vector-vs-FPR overlap.
- Risks: SystemZ has overlapping low/high 32-bit GPR views and vector/FPR sharing, so wrong subreg ordering or alt-order lists can corrupt allocation, copy legality, or debug numbering. `GRX32` is especially delicate because it merges low and high halves only when the high-word facility is available.
- Study notes: read the register families in order: GPRs, FPRs, vectors, then special regs. The comments about spill/allocation order are valuable because later RA heuristics in C++ assume this structure.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSchedule.td`

- Purpose: defines target-wide scheduling resource names and pulls in per-processor scheduling models.
- Important symbols/configuration: decoder-grouping `SchedWrite`s (`NormalGr`, `Cracked`, `GroupAlone*`, `BeginGroup`, `EndGroup`), parameterized latency marker `LSULatency`, generic write-latency families `WLat1..WLat30` and `WLat*LSU`, delayed register read `RegReadAdv`, execution-resource name families (`FXa*`, `FXb*`, `LSU*`, vector units, `FPU`/`DFU`), and special resources `VecFPd`, `VBU`, `MCD`.
- Dependencies: LLVM TableGen scheduling model infrastructure and included per-CPU schedule files `SystemZScheduleZ17.td` down to `SystemZScheduleZ196.td`.
- Integration role: serves as the shared vocabulary layer so each CPU-specific schedule file can map instruction regexes to common latency/resource names while preserving cross-model consistency.
- Risks: resource naming consistency matters. If a per-CPU file refers to a write/read resource not defined here, scheduling generation fails; if semantically mismatched, cost modeling silently degrades across many instructions.
- Study notes: this file is mostly scaffolding. Its main value is understanding the taxonomy: decoder grouping, latency tokens, register-read timing, functional units, and the include order for concrete machine models.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ13.td`

- Purpose: defines the Z13 machine scheduling model and a large regex-driven mapping from instruction names to decode grouping, latency, and functional-unit usage.
- Important symbols/configuration: `Z13Model` sets `UnsupportedFeatures`, `IssueWidth = 6`, `MicroOpBufferSize = 60`, `LoadLatency = 1`, `PostRAScheduler = 1`, `MispredictPenalty = 20`; local `WriteRes` bindings instantiate grouping rules, `LSULatency = 4`, per-latency writes, processor resources (`Z13_FXaUnit`, `Z13_LSUnit`, `Z13_VecUnit`, `Z13_VecFPdUnit`, `Z13_VBUnit`, `Z13_MCD`), and numerous `InstRW` regex assignments spanning scalar, FP, vector, transactional, system, and millicode-heavy instructions.
- Dependencies: uses abstract resources from `SystemZSchedule.td`, feature list `Arch11UnsupportedFeatures.List`, and instruction naming conventions from the generated/defined SystemZ instruction set.
- Integration role: supplies the concrete scheduler/cost model selected by `SystemZProcessors.td` for `arch11`/`z13`, affecting machine scheduling, throughput/latency heuristics, and grouping legality after RA.
- Risks: regex-based classification is powerful but fragile. Renaming instructions or adding variants without updating regexes can leave ops with default or wrong scheduling. Comments explicitly note pseudos expanded right after isel do not need modeling; if that expansion timing changes, the model may miss active instructions.
- Study notes: the file is easier to navigate by category than linearly. The first block establishes the machine model and resources; everything after is essentially an instruction-class database keyed by regex. The `InstRW` assignments also reveal backend naming conventions for many SystemZ instructions and pseudos.
