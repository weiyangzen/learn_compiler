## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.h`
- Purpose: declares `RISCVTargetLowering`, the central SelectionDAG lowering interface for the RISC-V backend. It owns target-specific legality, custom lowering, calling-convention lowering, atomic expansion, vector policy decisions, inline asm constraints, and several post-isel hooks.
- Important symbols: `RISCVTargetLowering`, many `override`s from `TargetLowering`, RVV helpers like `computeVLMax`, `computeVLMAXBounds`, `getM1VT`, register-part split/join hooks, and many `lower*` private helpers for individual DAG nodes. `RISCVVIntrinsicsTable::RISCVVIntrinsicInfo` plus `RISCVGenSearchableTables.inc` expose searchable intrinsic metadata.
- Configuration surface: behavior is heavily gated by `RISCVSubtarget` and by type/state objects such as `EVT`, `MVT`, `SelectionDAG`, `MachineFunction`, `AttributeList`, and `AtomicOrdering`. Several inline overrides encode backend policy directly, e.g. `preferZeroCompareBranch`, `supportKCFIBundles`, `getMaxSupportedInterleaveFactor`, jump-table handling, stack probing, and vector/store heuristics.
- Dependencies: includes `RISCV.h`, `RISCVCallingConv.h`, and LLVM codegen DAG/lowering headers. The class integrates with subtarget data, register info, machine mem operands, inline asm constraint parsing, and libcall/atomic lowering infrastructure.
- Integration role: this header is the contract between generic LLVM IR legalization/SelectionDAG code and RISC-V-specific lowering. Many later passes in this manifest rely on metadata conventions implied here, especially RVV state, CSR use, jump tables, KCFI, interleaving, and vector legality.
- Risks: this is a high-coupling surface. Small policy changes can affect legality, combine behavior, ABI lowering, atomics, or vector codegen globally. The large number of vector-specific hooks suggests subtle interactions between fixed-length vectors, scalable RVV containers, demand-bit reasoning, and custom node combines.
- Study notes: group methods by domain when reading implementation files: calling convention; memory/atomics; vector legality and RVV transforms; CSR/rounding; exception/KCFI; inline asm; DAG combines. The static RVV helpers and the `RISCVVIntrinsicsTable` namespace are likely anchor points for understanding vector lowering.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVIndirectBranchTracking.cpp`
- Purpose: machine-function pass that inserts LPAD markers (`AUIPC x0, imm20`) at indirect branch/call landing sites for RISC-V control-flow protection.
- Important symbols: `RISCVIndirectBranchTracking`, hidden CLI option `-riscv-landing-pad-label`, `emitLpad`, `isCallReturnTwice`, `createRISCVIndirectBranchTrackingPass`.
- Behavior: runs only when `RISCVMachineFunctionInfo::hasCFProtectionBranch()` is set. It inserts LPAD at function entry when the function is externally reachable (`hasAddressTaken` or non-local linkage), at address-taken basic blocks, and after calls to `returns_twice` functions. It also raises function/block alignment to `Align(4)` when LPAD is inserted.
- Dependencies: uses `RISCVInstrInfo` for `AUIPC`, `RISCVMachineFunctionInfo` for CF-protection enablement, `MachineFunctionPass`/`MachineInstrBuilder`, and function attributes from IR metadata.
- Integration role: this is a late machine-level hardening pass. It depends on prior lowering having preserved address-taken basic blocks and call information accurately. The emitted LPAD instruction becomes part of the final binary landing-pad scheme.
- Risks: correctness depends on complete identification of indirect targets and `returns_twice` call sites. The fixed-label option is fatal if the label exceeds 20 bits. Inserting after a call assumes the next insertion point is valid and that later passes preserve the marker semantics.
- Study notes: the chosen LPAD encoding is intentionally non-semantic (`AUIPC` to `x0`) and functions as a landing signature. The pass is small, so the interesting part is where `hasCFProtectionBranch()` is set and how assembler/linker/runtime consume the LPAD convention.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertReadWriteCSR.cpp`
- Purpose: machine-function pass that inserts `FRM` CSR save/write/restore around RVV floating-point instructions that require a static rounding mode.
- Important symbols: `RISCVInsertReadWriteCSR`, hidden option `-riscv-disable-frm-insert-opt`, `emitWriteRoundingModeOpt`, `emitWriteRoundingMode`, `SwapFRMImm`, `WriteFRMImm`, `WriteFRM`.
- Behavior: only runs when `RISCVSubtarget::hasVInstructions()` is true. The optimized path tracks current `FRM`, reuses it across instructions in a block, restores before unknown operations (`call`, `inline asm`, explicit `FRM` reads), and attaches implicit `FRM` uses to affected instructions. The fallback path wraps each static-rounding instruction individually.
- Dependencies: uses `RISCVII::getFRMOpNum` to locate round-mode operands from instruction descriptors, `MachineRegisterInfo` to allocate temporary GPR virtual registers, and target opcode definitions for CSR pseudos.
- Integration role: this is a post-instruction-selection repair pass bridging instruction encoding requirements and actual CSR state. It relies on instruction descriptors carrying round-mode metadata and on later passes honoring implicit `FRM` dependencies.
- Risks: optimization is local to a basic block and resets conservatively at calls/asm/reads, so cross-block reuse is intentionally absent. Any instruction that can affect or depend on `FRM` but is not recognized here could miscompile. The comment notes the start-of-block rounding mode is only approximated.
- Study notes: this pass handles floating-point RVV static rounding, not fixed-point VXRM. The division between `SwapFRMImm` and `WriteFRMImm` is key: first save-and-set, then overwrite without repeated saves until restore.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertVSETVLI.cpp`
- Purpose: major RVV state-materialization pass. It computes required `VL`/`VTYPE` state, inserts `VSETVLI`/`VSETIVLI`-family instructions, expands fault-only-first `vl` outputs to `PseudoReadVL`, and emits XSfmm `VSETTM`/`VSETTK` helpers.
- Important symbols: `RISCVInsertVSETVLI`, `BlockData`, `VSETVLIInfo`, `RISCVVSETVLIInfoAnalysis VIA`, stats `NumInsertedVSETVL` and `NumCoalescedVSETVL`, option `-riscv-insert-vsetvli-whole-vector-register-move-valid-vtype`, helpers `transferBefore`, `transferAfter`, `emitVSETVLIs`, `doPRE`, `coalesceVSETVLIs`, `insertReadVL`, `insertVSETMTK`.
- Algorithm: three explicit phases plus cleanup. Phase 1 computes per-block local effects; phase 2 runs forward dataflow to infer entry/exit RVV state; phase 3 inserts explicit configuration instructions. Afterwards it performs PRE-like hoisting, block-local coalescing/dead-store elimination, fault-first `vl` materialization, and XSfmm extra config insertion.
- Dependencies: depends on `RISCVSubtarget`, `RISCVVSETVLIInfoAnalysis`, `RISCVInstrInfo`, `RISCVII` TSFlags accessors, and optionally `LiveIntervals`/`SlotIndexes`/live debug analyses for precise AVL liveness and mutation of existing config instructions.
- Integration role: this is the core pass that turns abstract RVV requirements attached to pseudos into concrete hardware state management. Many downstream passes and encoders assume explicit `VL`/`VTYPE` defs/uses after this pass.
- Risks: correctness hinges on the abstract transfer functions matching every instruction that reads or mutates `VL`/`VTYPE`. The pass edits operands, moves defs, shrinks/splits live intervals, and reasons about PHI-provided AVL, so stale liveness or missing opcode classification would be dangerous. Several comments explicitly call out limitations around critical edges, SEW/LMUL-ratio-only states, and legality loops from `BUILD_VECTOR`.
- Study notes: read this with `RISCVInstrFormats*.td` and `RISCVVSETVLIInfoAnalysis` in mind; TSFlags-driven metadata is central. The most important conceptual split is between “required semantic state” and “compatible hardware state”, which explains why the pass can sometimes mutate or skip a `vsetvli` while preserving correctness.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInsertWriteVXRM.cpp`
- Purpose: machine-function pass that inserts writes to the `VXRM` CSR for vector fixed-point instructions requiring specific rounding modes.
- Important symbols: `VXRMInfo`, `BlockData`, `RISCVInsertWriteVXRM`, methods `computeVXRMChanges`, `computeAvailable`, `computeAnticipated`, `emitWriteVXRM`.
- Algorithm: phase 1 records per-block uses/outputs of `VXRM`; phase 2 performs forward dataflow for available `VXRM`; phase 3 performs backward dataflow for anticipated `VXRM`; phase 4 inserts `WriteVXRMImm` at points where anticipated state is not available. `VXRMInfo::intersectAnticipated` is relaxed when `hasVXRMPipelineFlush()` is true to enable profitable speculative hoisting.
- Dependencies: uses `RISCVII::getVXRMOpNum`, `RISCVInstrInfo::ignoresVXRM`, `RISCVSubtarget::hasVInstructions()` and `hasVXRMPipelineFlush()`, plus machine CFG traversal.
- Integration role: analogous to the FRM pass, but for fixed-point vector rounding. It translates per-instruction encoded VXRM operands into explicit CSR maintenance in emitted machine code.
- Risks: the pass intentionally does not split critical edges, so redundant writes remain possible. Unknown effects from calls/inline asm/explicit CSR writes force conservative states. Any instruction that uses VXRM without proper descriptor metadata bypasses the analysis.
- Study notes: `VXRMInfo` has three states: uninitialized, static imm, unknown. The availability/anticipation split is the key design choice; it tries to place writes as early as profitable but as late as necessary inside blocks.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormats.td`
- Purpose: base TableGen schema for RISC-V instruction encodings, pseudo instructions, opcode lookup tables, and TSFlags metadata shared across the backend.
- Important symbols: `InstFormat` enum records, `RISCVOpcode` table plus `lookupRISCVOpcodeByName`/`lookupRISCVOpcodeByValue`, `RISCVVConstraint`, `EltDeps`, `EEW`, `AltFmtType`, `RVInstCommon`, `RVInst`/`RVInst48`/`RVInst64`, `Pseudo*` classes, and core format templates (`RVInstR`, `RVInstI`, `RVInstS`, `RVInstB`, `RVInstU`, `RVInstJ`).
- Configuration surface: `RVInstCommon` packs many backend-critical flags into `TSFlags`, including vector overlap rules, SEW/VL/policy operands, rounding-mode presence, VXRM use, element dependence, EEW, altfmt, and XSfmmbase fields (`HasTWidenOp`, `HasTmOp`, `HasTkOp`).
- Dependencies: comments note required sync with `RISCVBaseInfo.h`; lookup tables feed code emitter/decoder support; TSFlags are consumed by machine passes such as `RISCVInsertReadWriteCSR`, `RISCVInsertWriteVXRM`, and `RISCVInsertVSETVLI`.
- Integration role: this file is foundational backend metadata. It defines how instruction records map to encodings and how analysis/transformation passes discover semantic properties from descriptors rather than hardcoding opcode lists everywhere.
- Risks: TSFlags bit layout is a fragile cross-file ABI inside the backend. Any bit repurposing or encoding mismatch with C++ consumers can silently break codegen passes. The format templates also define `.insn` directive encodings, so assembler-facing behavior depends on them.
- Study notes: this file is best read as infrastructure, not as concrete instruction definitions. The highest-value part is `RVInstCommon`: most C++ passes in this subset query exactly the flags defined there.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsC.td`
- Purpose: TableGen format templates for the compressed (`C`) extension and compressed `.insn` directive forms.
- Important symbols: `RISCVCOpcode` (`OPC_C0`, `OPC_C1`, `OPC_C2`), `RVInst16`, compressed format classes (`RVInst16CR`, `CI`, `CSS`, `CIW`, `CL`, `CS`, `CA`, `CB`, `CJ`, `CU`, `CLB`, `CLH`, `CSB`, `CSH`), and matching `DirectiveInsn*` classes.
- Encoding model: each template captures the shared fixed fields and leaves immediate-bit packing to subclasses when the compressed ISA has per-instruction layouts. Size is fixed at 2 bytes via `RVInst16`.
- Dependencies: builds on `RVInstCommon` and `InstFormat*` definitions from `RISCVInstrFormats.td`, so it inherits the same TSFlags and operand-table machinery.
- Integration role: provides reusable format skeletons for compressed instruction definitions elsewhere in the backend and for assembler `.insn` parsing/emission of 16-bit encodings.
- Risks: compressed immediates are highly nonuniform; subclasses must set the remaining `Inst` bits correctly. The file itself is declarative, but any mistake in a subclass using these templates will encode the wrong bit slices.
- Study notes: the value here is understanding how LLVM factors compressed encodings. `RVInst16` plus specialized subclasses mirror the ISA manual structure and keep the base file small.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsSpacemitV.td`
- Purpose: TableGen formats for SPACEMIT custom RVV dot-product instructions.
- Important symbols: custom opcode records `OPMMA` and `OPMMA_SLIDE`, descriptive `VTypeEncode`/`SlideEncode` lists, and format classes `SMTVMADot` and `SMTVMADotSlide`.
- Encoding model: both formats are 32-bit `InstFormatR`-style custom instructions using `OPC_CUSTOM_1`. They encode sign-mixing mode in bits `13-12`; the sliding variant also uses `funct2` in bits `15-14` and truncates `vs1` to `vs1{4-1}` in the encoded field.
- Dependencies: relies on base `RVInst` and opcode definitions from `RISCVInstrFormats.td`, plus vector register classes like `VR`, `VRM2`.
- Integration role: extends the backend’s declarative encoding layer for vendor-specific vector instructions while reusing standard operand naming/constraint machinery. `UseNamedOperandTable` and the tied/early-clobber constraints make these records suitable for asm/disasm and codegen matching.
- Risks: these are nonstandard custom encodings under `CUSTOM_1`, so collisions or downstream tool mismatches are possible if consumers do not share the same custom ISA contract. The partial `vs1` encoding in slide formats is notable and needs matching decode logic.
- Study notes: the `defvar` lists are naming aids for generating families of instructions elsewhere; this file only defines the format skeletons, not the complete instruction set.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsV.td`
- Purpose: TableGen format templates for standard RVV instructions, including vector config, arithmetic, unary, and load/store encodings.
- Important symbols: `RISCVVFormat` (`OPIVV`, `OPFVV`, `OPMVV`, etc.), memory-op enums (`RISCVMOP`, `RISCVLUMOP`, `RISCVSUMOP`), `RISCVWidth`, vector config classes (`RVInstVSetiVLi`, `RVInstVSetVLi`, `RVInstVSetVL`), arithmetic bases (`RVInstVBase`, `RVInstVV`, `RVInstVX`, `RVInstIVI`, `RVInstVUnary`, `RVInstVUnaryRd`), and vector load/store bases (`RVInstVLoadBase`, `RVInstVStoreBase` plus `VLU/VLS/VLX/VSU/VSS/VSX`).
- Configuration surface: config instructions explicitly `Defs = [VL, VTYPE]`; most vector ops `Uses = [VL, VTYPE]` and enable `VMConstraint`. Operand naming is standardized with `UseNamedOperandTable = true`.
- Dependencies: builds directly on the core opcode and instruction-format scaffolding in `RISCVInstrFormats.td`. C++ passes in this subset assume these records set `Uses` and TSFlags consistently.
- Integration role: this is the declarative encoding backbone for RVV. It is what makes `RISCVInsertVSETVLI.cpp` and related analyses meaningful: those passes reason about operands and flags defined through these templates.
- Risks: any mismatch between these templates and the TSFlags/operand-number accessors used by C++ passes can corrupt RVV state tracking. Because `VL`/`VTYPE` are implicit uses/defs here, downstream scheduling/liveness correctness depends on these declarations.
- Study notes: start with `RVInstVSet*` and `RVInstVBase`; they define the common contract for the rest of the RVV backend. The load/store templates also show how width, nf, and unit/strided/indexed modes are packed.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrFormatsXAIF.td`
- Purpose: TableGen encoding templates for AI Foundry ET extension instructions, formerly Esperanto ET-SoC-1 Minion extensions.
- Important symbols: alias `defvar` opcode bindings to custom/base opcode slots, and format classes `RVInstET1` through `RVInstET14`.
- Encoding model: all records use `InstFormatOther`, reflecting extension-specific layouts that do not fit standard R/I/S/etc. Several formats multiplex immediates and operand fields in unusual ways, e.g. split immediates across funct/rs slots or custom fixed bit patterns.
- Dependencies: relies on `RISCVOpcode` records from `RISCVInstrFormats.td`; comments point to external ISA documentation for the full semantic contract.
- Integration role: provides reusable format skeletons for defining proprietary/nonstandard instructions while keeping the base backend’s encoding infrastructure intact.
- Risks: these encodings depend on external specification details not present here, so maintenance requires careful cross-checking. Using `InstFormatOther` means generic emitter/decoder logic cannot infer much beyond the raw `Inst` layout.
- Study notes: this file is format-only. The meaningful structure is the variety of packing schemes; it shows how the backend accommodates vendor extensions that do not resemble standard RISC-V formats.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrGISel.td`
- Purpose: declares RISC-V-specific GlobalISel generic pseudos and maps them to target-specific `GINodeEquiv` DAG nodes.
- Important symbols: `RISCVGenericInstruction`, pseudos such as `G_SRAW`, `G_SRLW`, `G_SLLW`, `G_DIVW`, `G_DIVUW`, `G_REMUW`, `G_RORW`, `G_ROLW`, `G_CLZW`, `G_CTZW`, `G_FCVT_W_RV64`, `G_FCVT_WU_RV64`, `G_FCLASS`, `G_READ_VLENB`, `G_VMCLR_VL`, `G_VMSET_VL`, `G_SPLAT_VECTOR_SPLIT_I64_VL`, `G_VSLIDEDOWN_VL`, `G_VMV_V_V_VL`, `G_VSLIDEUP_VL`, `G_CLSW`.
- Dependencies: uses GlobalISel’s `GenericInstruction`/`GINodeEquiv` infrastructure and references RISC-V target node names such as `riscv_sraw`, `riscv_read_vlenb`, and RVV-specific pseudo nodes.
- Integration role: bridges GlobalISel IR-like generic instructions and the RISC-V backend’s target-specific selection layer. It lets legalizer/selector code name operations that do not have direct generic opcodes or need RISC-V-specific semantics.
- Risks: these are pseudo-level contracts; operand typing must match the corresponding selector/legalizer expectations exactly. Several instructions carry explicit immediate rounding-mode or policy operands, so mismatches would show up late during selection.
- Study notes: this file is intentionally small and organizational. The main thing to track is which operations require RISC-V-specific pseudos in GISel rather than reusing generic opcodes.
