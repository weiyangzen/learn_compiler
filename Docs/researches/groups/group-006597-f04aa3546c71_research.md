## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ17.td`
Purpose: TableGen scheduling model for the z17 SystemZ CPU. It defines machine-wide decode/issue limits plus per-instruction `InstRW` mappings that drive post-isel scheduling and cost heuristics.

Important symbols/configuration: `Z17Model` sets `IssueWidth = 6`, `MicroOpBufferSize = 60`, `MispredictPenalty = 20`, `PostRAScheduler = 1`, and `UnsupportedFeatures = Arch15UnsupportedFeatures.List`. Core scheduling building blocks are decoder group markers (`NormalGr`, `BeginGroup`, `EndGroup`, `Cracked`, `GroupAlone{,2,3}`), latency shorthands (`WLat1..WLat30`, `LSULatency`), read adjustment (`RegReadAdv`), and execution resources (`Z17_FXaUnit`, `Z17_FXbUnit`, `Z17_LSUnit`, `Z17_VecUnit`, `Z17_VecFPdUnit`, `Z17_VBUnit`, `Z17_MCD`). `InstRW` rules are regex-based and cover scalar integer, FP/HFP/DFP, vector, string, system, transactional, and assist instructions.

Dependencies/integration: This file depends on shared TableGen definitions such as `SchedMachineModel`, `ProcResource`, `SchedWrite`, `InstRW`, and externally-defined feature lists/opcode names. It integrates with SystemZ instruction definitions by matching mnemonic regexes and assigning scheduler classes used by LLVM’s machine scheduler and itinerary-like cost logic.

Risks: The file is heavily regex-driven and copy-heavy; a wrong regexp, overlap, or missing new mnemonic can silently mis-model scheduling. Long stretches of `WLat30`/`MCD` are coarse approximations for complex instructions. Duplication across CPU generations increases divergence risk. `LoadLatency` is intentionally bypassed in favor of `LSULatency`, which is easy to overlook.

Study notes: z17 is notably richer than older models: split integer pipes (`FXa`/`FXb`), explicit vector subresources, a blocking FP divide/sqrt vector resource, and a virtual branch unit. It is a good reference for how newer SystemZ models encode vector-heavy and special-function behavior.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ196.td`
Purpose: Scheduling model for the older z196 CPU, used for instruction scheduling and cost estimation.

Important symbols/configuration: `Z196Model` sets `IssueWidth = 3`, `MicroOpBufferSize = 40`, `MispredictPenalty = 16`, and `UnsupportedFeatures = Arch9UnsupportedFeatures.List`. Resources are simpler than z17: `Z196_FXUnit`, `Z196_LSUnit`, `Z196_FPUnit`, `Z196_DFUnit`, and `Z196_MCD`, with `WriteRes` aliases `FXU`, `LSU`, `FPU`, `DFU`, plus timed variants `FXU2..6`, etc. It uses `NormalGr`/`GroupAlone{,2,3}` but no `Cracked` or virtual branch unit. Instruction mappings cover scalar integer, FP, HFP, DFP, system, and string/security operations.

Dependencies/integration: Same TableGen scheduling framework as other SystemZ models; it binds regex-matched instruction names to scheduler resources so generated backend tables can steer LLVM’s scheduler.

Risks: This model is materially coarser than z17. Branches are often modeled on `LSU`, complex ops fall back to `MCD`, and there is no explicit vector scheduling section here. Because the file is large and repetitive, per-op latency/resource drift across generations is easy to introduce during maintenance.

Study notes: Compared with z17/zEC12, z196 shows the baseline organization of SystemZ scheduling files: machine model header, generic latency aliases, resource definitions, then a long `InstRW` catalog. Its simpler resource graph helps when learning the backend’s scheduling vocabulary before reading newer models.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZEC12.td`
Purpose: Scheduling model for zEC12, sitting between z196 and newer z13+/z17 models.

Important symbols/configuration: `ZEC12Model` uses `IssueWidth = 3`, `MicroOpBufferSize = 40`, `MispredictPenalty = 16`, and `UnsupportedFeatures = Arch10UnsupportedFeatures.List`. Resource set extends z196 with `ZEC12_VBUnit` and `WriteRes<VBU>`, allowing branches/traps/NOP hints to avoid overloading LSU scheduling. Other resources are `FXU`, `LSU`, `FPU`, `DFU`, and `MCD`. It includes transactional execution (`TBEGIN`, `TEND`, `TABORT`, `ETND`, `NTSTG`) and processor-assist scheduling not present in z196’s visible subset.

Dependencies/integration: Same TableGen scheduler machinery; regex mappings feed generated schedule classes consumed by the SystemZ backend.

Risks: Like z196, the model relies on large mnemonic regex blocks and approximate long-latency placeholders. The added branch unit improves fidelity, but the file still duplicates substantial content from neighboring CPU models, so consistency bugs are plausible. Special cases such as `TR`, `TBEGIN`, and system instructions are modeled with coarse buckets rather than detailed microarchitectural behavior.

Study notes: zEC12 is useful as a transition point: it introduces explicit branch scheduling and transactional-execution coverage while still using the older `FXU`/`FPU`/`DFU` resource style rather than z17’s more granular split.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.cpp`
Purpose: Implements SystemZ-specific SelectionDAG lowering hooks for memory/string libcalls and target DAG node naming.

Important symbols/configuration: `SystemZSelectionDAGInfo::getTargetNodeName` only adds a custom name for `SystemZISD::GET_CCMASK`; other names come from generated info. Helper functions are the core of the file:
`getMemMemLenAdj`, `createMemMemNode`, `emitMemMemImm`, `emitMemMemReg`, `memsetStore`, `addIPMSequence`, and `getBoundedStrlen`.
Lowering methods specialize `memcpy`, `memset`, `memcmp`, `memchr`, `strcpy`/`stpcpy`, `strcmp`, `strlen`, and `strnlen` using SystemZ DAG opcodes such as `MVC`, `MEMSET_MVC`, `XC`, `CLC`, `SEARCH_STRING`, `STPCPY`, `STRCMP`, `IPM`, and `SELECT_CCMASK`.

Dependencies/integration: Depends on generated SDNode metadata (`SystemZGenSDNodeInfo.inc`), `SelectionDAG`, `SystemZTargetMachine.h`, and `SystemZISD` opcodes declared in the header/generated files. These hooks are called by generic LLVM libcall lowering to emit SystemZ-specific DAGs that later become pseudo-instructions and machine instructions.

Risks: The mem-mem helpers rely on target-specific length conventions where pseudo expansion adds back 1 or 2 bytes; off-by-one mistakes would be backend bugs. Variable-size lowering always widens length to `i64` for register cases. `memcmp`/`strcmp` intentionally swap operands to map condition-code semantics into the desired signed result; that inversion is subtle and easy to break. Volatile operations intentionally fall back by returning empty `SDValue`.

Study notes: This file is the best entry point for understanding how SystemZ uses string/memory instructions as first-class lowering targets instead of expanding to loops. The `addIPMSequence` helper is also a compact example of condition-code materialization on SystemZ.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSelectionDAGInfo.h`
Purpose: Declares the SystemZ SelectionDAG target-info subclass and the SystemZ-specific DAG opcode namespace additions.

Important symbols/configuration: `SystemZISD::NodeType` adds `GET_CCMASK` after the generated opcode range. `SystemZISD::isPCREL` classifies `PCREL_WRAPPER` and `PCREL_OFFSET`. `SystemZSelectionDAGInfo` overrides target hooks for `Memcpy`, `Memset`, `Memcmp`, `Memchr`, `Strcpy`, `Strcmp`, `Strlen`, and `Strnlen`, returning either an `SDValue` or `(value, chain)` pair depending on the libcall.

Dependencies/integration: Inherits from `SelectionDAGGenTargetInfo`, includes generated SDNode enums from `SystemZGenSDNodeInfo.inc`, and is exposed through `SystemZSubtarget::getSelectionDAGInfo()`.

Risks: The header only exposes `GET_CCMASK` explicitly; other opcodes are generated elsewhere, so readers need both this file and generated headers to fully map the namespace. The libcall override surface is broad, so declaration/definition drift would be easy to introduce if new hooks are added upstream.

Study notes: This header is small but central: it defines the backend’s custom DAG identity and advertises which libcalls SystemZ handles specially during DAG lowering.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZShortenInst.cpp`
Purpose: MachineFunction pass that rewrites already-selected SystemZ instructions into shorter encodings when register constraints and liveness allow.

Important symbols/configuration: `SystemZShortenInst` requires `NoVRegs`, runs backward per block, and uses `LiveRegUnits` to ensure shortening does not clobber live subregisters or CC state. Key helpers:
`shortenIIF` narrows `IILF`/`IIHF` into halfword-immediate loads if the other half of the `GR64` is dead.
`shortenOn0`, `shortenOn01`, `shortenOn001` check whether operands are encodable in 4-bit register fields.
`shortenOn001AddCC` additionally adds a dead implicit `CC` def.
`shortenFPConv` and `shortenFusedFPOp` rewrite vector-style FP forms into shorter scalar register encodings with operand reordering.
The main switch covers many `W*` FP/vector instructions, vector load/store narrowing, and a generic fallback via `SystemZ::getTwoOperandOpcode`.

Dependencies/integration: Uses `SystemZInstrInfo`, `SystemZRegisterInfo`, `SystemZMC` register helpers, machine pass infrastructure, and live-register analysis utilities. It sits after register allocation and depends on physical registers and ties being settled.

Risks: This pass mutates operand order, ties operands, and adds implicit defs; mistakes can corrupt machine semantics. It depends on exact operand layouts for each opcode family. The comment “For z13 we prefer LDE over LE” is embedded in a general pass, so architecture-specific profitability assumptions are easy to miss. The generic two-address conversion also masks shift immediates specially, which is another subtle target rule.

Study notes: This is a compact example of late MIR peephole optimization shaped by instruction encoding constraints rather than high-level semantics. The backward liveness walk is essential to understand why some shrink opportunities are legal only after RA.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.cpp`
Purpose: Implements SystemZ subtarget initialization, feature sanitization, calling-convention register selection, subregister-liveness toggle, and symbol-addressing decisions.

Important symbols/configuration: `UseSubRegLiveness` is a hidden command-line flag (`systemz-subreg-liveness`). `initializeSubtargetDependencies` sets default CPU/TuneCPU, parses features, then force-disables vector extensions when `HasSoftFloat` or `!HasVector`. `initializeSpecialRegisters` chooses `SystemZXPLINK64Registers` vs `SystemZELFRegisters`. `isAddressedViaADA` decides when globals must use the z/OS ADA mechanism, based on declaration/linkage/section-kind/alignment. `isPC32DBLSymbol` decides when `LARL`/PC32DBL-style addressing is legal, with different z/OS and code-model rules.

Dependencies/integration: Depends on generated subtarget info, object-file/section classification, `SystemZTargetLowering`, and target triple properties. The constructor wires together subtarget info, special registers, instruction info, lowering, and frame lowering.

Risks: Feature normalization is intentionally opinionated: disabling `HasVector` cascades through many related booleans, so any new vector feature must be added here or it may remain inconsistently enabled. Addressing decisions mix ABI, object format, alignment, linkage, and code model; small changes can affect relocation selection globally.

Study notes: The most interesting logic is not CPU parsing itself but the ABI/addressing policy. `isAddressedViaADA` and `isPC32DBLSymbol` explain how this backend decides between relative addressing and z/OS-specific indirection.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSubtarget.h`
Purpose: Declares the SystemZ subtarget object, its feature bits, and the backend services hung off it.

Important symbols/configuration: The class stores `TargetTriple`, `SpecialRegisters`, `InstrInfo`, `TLInfo`, `TSInfo`, and `FrameLowering`. Generated feature booleans are materialized through `GET_SUBTARGETINFO_MACRO`. Public hooks expose instruction info, register info, target lowering, SelectionDAG info, frame lowering, and policy toggles: machine scheduler enabled, alias analysis enabled, early if-conversion enabled, optional subreg liveness, XRay support enabled. ABI helpers include `isTargetELF`, `isTargetGOFF`, `isTargetXPLINK64`, `isTargetzOS`, plus `isAddressedViaADA` and `isPC32DBLSymbol`.

Dependencies/integration: Central subtarget declaration included across the SystemZ backend. It ties generated subtarget metadata to concrete backend components.

Risks: Because this class owns many backend policy decisions, any new feature bit or ABI mode usually requires corresponding accessor and normalization work here and in the `.cpp`. The template accessors for special registers/frame lowering assume correct dynamic type selection elsewhere.

Study notes: This header is the hub for backend configuration. When tracing “why did the backend choose X,” this class is often where feature/ABI policy becomes visible to the rest of the target.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTDC.cpp`
Purpose: IR-level optimization pass that replaces certain floating-point classification/comparison patterns with the SystemZ Test Data Class intrinsic (`llvm.s390.tdc`) when profitable.

Important symbols/configuration: `SystemZTDCPass` tracks candidate instructions in `ConvertedInsts` as `(value, mask, worthy)` tuples, queues boolean combiners in `LogicOpsWorklist`, and remembers removable intermediates in `PossibleJunk`. `convertFCmp` recognizes comparisons against `0`, `+/-inf`, and `+/-minnorm`, optionally folding `fabs`. `convertICmp` handles sign-bit checks via `bitcast` and canonicalization of existing `llvm.s390.tdc` calls compared against zero. `convertLogicOp` combines two mapped TDC predicates on the same value using `and/or/xor` mask algebra. `runOnFunction` bails out for soft-float subtargets, builds mappings, folds logic, then replaces worthy instructions with intrinsic calls plus `icmp ne` against zero.

Dependencies/integration: Requires `TargetPassConfig` to inspect the current `SystemZSubtarget`, uses IRBuilder and `IntrinsicsS390`, and operates at LLVM IR before instruction selection.

Risks: Profitability is heuristic and encoded via the `worthy` flag; some matches are intentionally deferred unless they fold into something better. The mask logic is dense and domain-specific, especially around min-normal constants and NaN/unordered cases. Because replacements happen in reverse discovery order, correctness depends on the mapping graph remaining acyclic enough for dead earlier nodes to fall out cleanly.

Study notes: This is a good example of a target-specific IR combiner. The pass does not merely recognize an intrinsic; it builds a mask algebra over floating-point classes, then opportunistically collapses boolean logic into one TDC query.
