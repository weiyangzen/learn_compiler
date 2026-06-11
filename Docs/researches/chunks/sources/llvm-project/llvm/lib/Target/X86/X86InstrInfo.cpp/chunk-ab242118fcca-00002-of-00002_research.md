## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp`

This chunk implements late X86 `TargetInstrInfo` behavior around memory folding/unfolding, scheduling, execution-domain switching, reassociation, outlining, register clearing, and a small machine-combiner transform.

Purpose:
- Controls when register-memory forms may replace explicit loads, including scalar partial-register load safety.
- Splits folded memory operands back into load/op/store sequences for MachineInstr and SelectionDAG paths.
- Provides X86-specific scheduling, execution-domain, latency, reassociation, debug-value, outlining, and combiner hooks.

Important symbols:
- `isNonFoldablePartialRegisterLoad(...)`: rejects folding scalar loads like `MOVSSrm`, `MOVSDrm`, `VMOVSHZrm` into users that would read undefined upper bits. It contains large allowlists for scalar `SS`, `SD`, and `SH` users.
- `X86InstrInfo::foldMemoryOperandImpl(...)`: folds explicit loads or constant-zero/all-ones pseudo-loads into memory operands, with checks for masks, subregs, APX relocation compatibility, partial-register hazards, alignment, broadcasts, and constant-pool materialization.
- `foldMemoryBroadcast(...)`: folds broadcast loads via broadcast fold tables and may commute the instruction once.
- `extractLoadMMOs(...)` / `extractStoreMMOs(...)`: split combined load-store memory operands while preserving or cloning `MachineMemOperand` metadata.
- `unfoldMemoryOperand(...)`: expands folded memory instructions into explicit load/broadcast, register operation, and optional store forms.
- `getBroadcastOpcode(...)`: maps fold-table broadcast type plus register spill size to AVX512 broadcast opcodes.
- `areLoadsFromSameBasePtr(...)` and `shouldScheduleLoadsNear(...)`: recognize nearby loads from the same address base and decide scheduling affinity.
- `getExecutionDomainCustom(...)`, `setExecutionDomainCustom(...)`, `getExecutionDomain(...)`, `setExecutionDomain(...)`: switch SSE/AVX/AVX512 instructions between packed-single, packed-double, and integer execution domains using generated replaceable-instruction tables.
- `isHighLatencyDef(...)`: classifies div/sqrt/gather/scatter operations as high latency.
- `isAssociativeAndCommutative(...)`: enumerates integer/vector ops eligible for reassociation, with floating add/mul gated on `FmReassoc` and `FmNsz`.
- `describeLoadedValue(...)`: describes parameter values for debug info through `LEA`, immediate moves, register moves, zeroing XOR, and `MOVSX64rr32`.
- Machine outliner hooks: `getOutliningCandidateInfo`, `isFunctionSafeToOutlineFrom`, `getOutliningTypeImpl`, `buildOutlinedFrame`, `insertOutlinedCall`.
- `buildClearRegister(...)`: emits target-specific register zeroing for GPR, XMM/YMM/ZMM, and mask registers.
- `getMachineCombinerPatterns(...)` / `genAlternativeDpCodeSequence(...)`: replaces slow `VPDPWSSD*` with `VPMADDWD*` plus `VPADDD*` when the subtarget lacks fast dot-product support.
- `insertCodePrefetchInstr(...)`: emits `PREFETCHIT1` using RIP-relative global addressing.

Dependencies and configuration:
- Relies heavily on generated opcode/table data: `X86::...`, `X86II` flags, `X86FoldTableEntry`, `lookupFoldTable`, `lookupUnfoldTable`, `lookupBroadcastFoldTable`, `X86ReplaceableInstrs.def`, and `X86GenInstrInfo.inc`.
- Subtarget feature gates drive legality and opcode choice: `hasNDD`, `hasAVX512`, `hasVLX`, `hasBWI`, `hasDQI`, `hasAVX2`, `hasAVX`, `hasSSE1`, `hasMMX`, `hasFastDPWSSD`, `is64Bit`, `isUnalignedMem16Slow`.
- Global/config flags visible here include `NoFusing` and `X86EnableAPXForRelocation`.
- Uses core LLVM codegen APIs: `MachineFunction`, `MachineInstr`, `MachineOperand`, `MachineMemOperand`, `MachineRegisterInfo`, `LiveIntervals`, `VirtRegMap`, `SelectionDAG`, `MachineSDNode`, `TargetRegisterInfo`, `TargetSchedModel`, `MachineOutliner`.

Integration role:
- This is target-specific glue between generic LLVM machine optimizations and X86 encoding/legalization constraints.
- Memory folding/unfolding integrates with register allocation, instruction selection, peepholes, and scheduling.
- Execution-domain switching supports domain-fixing passes that reduce domain-crossing penalties without changing semantics.
- Reassociation and machine combiner hooks expose X86-safe algebraic transforms to generic optimization infrastructure.
- Outliner hooks define which X86 machine instruction sequences can be deduplicated into helper functions.
- Debug-value description helps preserve parameter location information through common X86 materialization instructions.

Risks:
- The partial-register folding allowlists are fragile: missing a scalar-safe opcode blocks optimization, but incorrectly allowing a vector-wide user can introduce undefined upper-lane behavior.
- Memory folding must preserve mask semantics; the same-mask check explicitly rejects cases where active destination elements could consume masked-off source elements.
- Subregister mismatch checks prevent silent load-width changes; relaxing them would be correctness-sensitive.
- Constant-pool folding is disabled for large code model and x86-32 PIC because address materialization may be invalid or unavailable at the fold point.
- Execution-domain rewriting depends on exact immediate-mask translation for blends; incorrect `AdjustBlendMask` use can alter lane selection.
- Outlining rejects stack-pointer, RIP, CFI, and red-zone-sensitive cases; these are ABI and unwind correctness constraints.
- `isHighLatencyDef` and opcode allowlists are manually maintained and likely need updates when new X86 opcodes are added.

Study notes:
- Start with the memory fold path: `foldMemoryOperandImpl` checks legality, builds address operands, then delegates to lower-level folding/fusing helpers.
- Compare MachineInstr and SelectionDAG `unfoldMemoryOperand` implementations; they perform the same conceptual split but preserve metadata differently.
- Treat opcode lists as semantic policy, not noise: each list encodes a legality boundary for folding, latency, scheduling, or reassociation.
- Pay attention to X86 memory operand layout: this code repeatedly assumes `X86::AddrNumOperands` and named indices like `AddrBaseReg`, `AddrDisp`, `AddrScaleAmt`, `AddrIndexReg`, `AddrSegmentReg`.
- For ABI/debug relevance, focus on `describeLoadedValue`, outliner safety checks, serializable target flags, and prefetch/global address construction.
