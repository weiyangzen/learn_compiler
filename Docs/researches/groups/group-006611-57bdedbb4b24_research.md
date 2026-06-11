## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86LegalizerInfo.h`
- Purpose: declares the X86 GlobalISel legalizer interface, i.e. target-specific legalization rules/hooks layered on `LegalizerInfo`.
- Important symbols: `X86LegalizerInfo`, stored `const X86Subtarget &Subtarget`, constructor taking `X86Subtarget` and `X86TargetMachine`, overrides `legalizeCustom` and `legalizeIntrinsic`.
- Custom legalization surface visible here: helpers for `G_BUILD_VECTOR`, integer/FP conversion opcodes, narrowing stores, rounding-mode ops, and `GLOBAL_VALUE`; this indicates X86 needs hand-written legalization for several nontrivial generic ops.
- Dependencies/integration: depends on GlobalISel legalization APIs and subtarget feature queries; the retained `Subtarget` reference is the key mechanism for per-CPU/per-mode legalization decisions.
- Risks/study notes: the file is declaration-only, so legality policy and exact opcode rewrites are elsewhere; the comment explicitly says this should eventually be TableGen-generated, so handwritten coverage may lag new generic opcodes.

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86PostLegalizerCombiner.cpp`
- Purpose: implements the X86 post-legalization GlobalISel combiner pass, restricted to combines that preserve legality on generic `MachineInstr`s.
- Important symbols/config: `createCombinerInfo()` sets `AllowIllegalOps=true`, `ShouldLegalizeIllegal=false`, `MaxIterations=1`, `ObserverLvl=SinglePass`, and disables full DCE because legalization already does it. Generated rule machinery is pulled from `X86GenPostLegalizeGICombiner.inc`.
- Core implementation: `X86PostLegalizerCombinerImpl` subclasses `Combiner`, holds `CombinerHelper`, generated rule config, and `X86Subtarget`; `tryCombineAll()` delegates into generated matcher logic.
- Integration role: exposed in both legacy PM (`X86PostLegalizerCombinerLegacy`) and new PM (`X86PostLegalizerCombinerPass`); requires/preserves dominator tree, CSE, and GlobalISel value tracking, and only runs on already-legalized functions that did not fail ISel.
- Risks/study notes: compile-time is explicitly constrained by one-pass iteration, so missed secondary combine opportunities are an intentional tradeoff; correctness depends heavily on generated matcher tables and on the assumption that all transforms remain legal post-legalization.

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86PreLegalizerCombiner.cpp`
- Purpose: implements the X86 pre-legalization GlobalISel combiner, intended for generic-MI simplifications before legalization.
- Important symbols/config: `createCombinerInfo()` also permits illegal ops, but unlike the post-legalizer pass it enables full DCE because pre-legalized IR may still contain dead instructions. Generated rules come from `X86GenPreLegalizeGICombiner.inc`.
- Core implementation: `X86PreLegalizerCombinerImpl` mirrors the post-legalizer structure, but `CombinerHelper` is created with `IsPreLegalize=true`.
- Integration role: available in legacy and new pass managers; depends on `TargetPassConfig`, dominator tree, CSE, and GISel value tracking; optimization enablement is gated by codegen opt level and, in the legacy pass, `skipFunction(F)`.
- Risks/study notes: the new-PM `run()` ignores the boolean result of `Impl.combineMachineInstrs()` and always returns preserved analyses, unlike the post-legalizer pass; that is likely intentional but worth checking if analysis invalidation issues appear.

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.cpp`
- Purpose: implements X86 register-bank selection for GlobalISel, deciding whether generic values/instructions should live in GPR, FP/PSR, or vector banks.
- Important symbols: constructor validates generated bank setup; FP inference helpers `isFPIntrinsic`, `hasFPConstraints`, `onlyUsesFP`, `onlyDefinesFP`; mapping builders `getPartialMappingIdx`, `getInstrPartialMappingIdxs`, `getInstrValueMapping`, `getSameOperandsMapping`, `getInstrMapping`, and `getInstrAlternativeMappings`.
- Mapping policy highlights: scalar integers/pointers map to GPR sizes; scalar FP maps to SSE-backed FP banks when supported, otherwise PSR/x87-like banks; vectors map by bit-width. Loads/stores are context-sensitive and may switch to FP banks by inspecting producer/consumer instructions.
- Integration role: bridges generic opcodes to generated register-bank tables from `X86GenRegisterBank.inc` / `X86GenRegisterBankInfo.def`, and uses `X86Subtarget` features (`hasSSE1`, `hasSSE2`) plus `MachineRegisterInfo` types.
- Risks/study notes: several paths `llvm_unreachable` on unsupported sizes or operand layouts, so new LLT shapes/opcodes require explicit updates; FP inference is heuristic and recursive with `MaxFPRSearchDepth=2`, which limits compile-time but can misclassify ambiguous PHI/copy chains.

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86RegisterBankInfo.h`
- Purpose: declares the X86-specific `RegisterBankInfo` layer and the generated base wrapper `X86GenRegisterBankInfo`.
- Important symbols: generated bank declarations via `X86GenRegisterBank.inc`; static partial/value mapping tables; private helpers for same-operand mapping, operand-bank tracking, and FP-only/FP-def inference; `MaxFPRSearchDepth` hardcoded to 2.
- Public API: constructor, `getInstrAlternativeMappings`, `applyMappingImpl`, and `getInstrMapping`.
- Integration role: this is the interface GlobalISel bank-select uses to ask “how should this generic MI be banked?” and “how do I materialize the chosen mapping?”.
- Risks/study notes: comments indicate the class should eventually be TableGen-generated; as written, handwritten policy and generated tables must stay aligned manually.

## `sources/llvm-project/llvm/lib/Target/X86/ImmutableGraph.h`
- Purpose: header-only immutable DAG container optimized for dense traversal and compact node/edge set representations.
- Important symbols: template `ImmutableGraph<NodeValueT, EdgeValueT>`, nested `Node`, `Edge`, `NodeSet`, `EdgeSet`, plus `ImmutableGraphBuilder<GraphT>` and `GraphTraits` specialization.
- Data model: graph storage is two contiguous arrays (`Node[]`, `Edge[]`); each node stores a pointer to the start of its edge run, and a terminator node stores the final end pointer. `NodeSet`/`EdgeSet` use `BitVector` keyed by array indices for O(1)-style membership and compact memory.
- Integration role: provides LLVM graph traversal compatibility through `GraphTraits`, making it usable with generic graph algorithms while preserving cache locality.
- Risks/study notes: `size_type` is `int`, so very large graphs are constrained; iterator end is encoded with `-1`; correctness assumes nodes/edges belong to the owning graph; `trim()` remaps indices but trusts caller-supplied trim sets to preserve intended DAG semantics.

## `sources/llvm-project/llvm/lib/Target/X86/MCA/CMakeLists.txt`
- Purpose: builds the `LLVMX86TargetMCA` component from `X86CustomBehaviour.cpp`.
- Important configuration: links against `CodeGenTypes`, `MC`, `MCA`, `MCParser`, `Support`, `TargetParser`, `X86Desc`, and `X86Info`.
- Integration role: adds the target-specific llvm-mca support library into the broader X86 component.
- Risks/study notes: only one source file is listed, so all X86 MCA customization for this subset lives behind that single implementation.

## `sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.cpp`
- Purpose: implements X86-specific llvm-mca instruction post-processing not expressible in scheduling models alone.
- Important symbols: `X86InstrPostProcess::setMemBarriers`, `useStackEngine`, `postProcessInstruction`, factory `createX86InstrPostProcess`, and exported initializer `LLVMInitializeX86TargetMCA`.
- Behavior: marks `MFENCE` as both load/store barrier, `LFENCE` as load barrier, `SFENCE` as store barrier; for `PUSH`/`POP`, removes the `RSP` def to approximate stack-engine optimization.
- Integration role: registers an `InstrPostProcess` hook for both x86-32 and x86-64 targets through `TargetRegistry::RegisterInstrPostProcess`.
- Risks/study notes: comments explicitly admit the stack-engine model is incomplete, especially for sync-uops and `PUSHF/POPF`; analysis consumers should treat this as a deliberate approximation, not a precise microarchitectural model.

## `sources/llvm-project/llvm/lib/Target/X86/MCA/X86CustomBehaviour.h`
- Purpose: declares the X86 llvm-mca post-processing hook class.
- Important symbols: `X86InstrPostProcess` deriving from `InstrPostProcess`, private helpers `setMemBarriers` and `useStackEngine`, override `postProcessInstruction`.
- Integration role: the class is the target-specific customization point consumed by `X86CustomBehaviour.cpp` registration code.
- Risks/study notes: header comments document intent clearly: this is for behavior not well captured by scheduling models, which implies future microarchitectural quirks may accumulate here.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMX86Desc` MC/target-description library.
- Important configuration: source list spans printers, comments, encoding optimization, asm backend, target descriptor, asm info, code emitter, Mach-O/ELF/COFF object writers, mnemonic tables, and COFF streamers.
- Dependencies: links `BinaryFormat`, `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`, `TargetParser`, and `X86Info`.
- Integration role: this is the core MC-layer X86 description library used by assembly printing, encoding, relocation/object emission, and related tooling.
- Risks/study notes: because many ABI- and encoding-critical units are co-located here, changes can affect assemblers, disassemblers, object writers, and tools like `llvm-mca` transitively.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ATTInstPrinter.cpp`
- Purpose: prints `MCInst` objects in AT&T syntax, including aliases and a number of X86-specific mnemonic/rendering special cases.
- Important symbols: `printExprOperand`, `printRegName`, `printInst`, `printVecCompareInstr`, `printOperand`, `printMemReference`, `printSrcIdx`, `printDstIdx`, `printMemOffset`, `printU8Imm`, `printSTiRegOperand`; generated alias support via `X86GenAsmWriter.inc`.
- Behavior highlights: special-cases `CALLpcrel32` in 64-bit mode to print `callq`; rewrites `DATA16_PREFIX` to `data32` in 16-bit mode; decodes many compare immediates into mnemonic variants for scalar/vector compare families, including EVEX broadcast/mask formatting.
- Integration role: depends on MC instruction descriptors/TSFlags from `X86BaseInfo.h` and on comment emission helpers from `X86InstComments.h`; this is one of the user-visible assembly front ends for X86 MC.
- Risks/study notes: the compare-print logic is large and opcode-enumerative, so new compare instructions or new TSFlag combinations require manual coverage; symbolization short-circuiting in memory printing means textual output can deliberately omit raw addressing detail.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ATTInstPrinter.h`
- Purpose: declares the AT&T syntax instruction printer class.
- Important symbols: `X86ATTInstPrinter`, overrides for expression/register/instruction/operand printing, helpers for many memory-operand spellings, `printVecCompareInstr`, generated alias hooks, and `HasCustomInstComment`.
- Integration role: extends `X86InstPrinterCommon` with AT&T-specific formatting conventions and helper entry points used by generated asm-writer code.
- Risks/study notes: many “typed” memory/index printing methods are thin wrappers over shared helpers, so operand-type distinction often matters only for call sites/generated printing, not implementation behavior.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86AsmBackend.cpp`
- Purpose: implements the X86 assembler backend: fixup evaluation/application, branch/immediate relaxation, nop emission, auto-padding/alignment, object-writer backend selection, and Darwin compact-unwind generation.
- Important symbols/config: CLI flags `x86-align-branch-boundary`, `x86-align-branch`, `x86-branches-within-32B-boundaries`, `x86-pad-max-prefix-size`, hidden padding toggles; main class `X86AsmBackend`; target-specific backends for ELF/COFF/Mach-O; streamer hook `X86_MC::emitInstruction`.
- Core behavior: determines when branch alignment or macro-fusion-aware boundary alignment is needed; can enlarge encodings via relaxation or extra prefixes; adjusts PC-relative fixups, overflow-checks fixup values, emits optimal nop sequences, and selects backend/object-writer by triple.
- ABI/object role: this is central to machine-code bytes and relocation semantics for X86 object emission across ELF, COFF, Mach-O, plus Darwin compact unwind encoding from CFI streams.
- Risks/study notes: very stateful padding logic (`PrevInst`, `PendingBA`, fragment positions) is fragile around inserted fragments and labels; many correctness conditions depend on TSFlags, symbol specifiers, and target mode. The Darwin unwind encoder is especially format-sensitive and bails out to DWARF on many shapes.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86BaseInfo.h`
- Purpose: defines X86 MC-layer enums, flags, helpers, and instruction metadata decoding used across backend, printer, and encoder code.
- Important symbols: memory operand slot constants, rounding/prefix enums, `CondCode`, macro-fusion classifiers, branch-alignment enums, segment-override encodings, `X86II::TOF` operand flags, extensive `TSFlags` bitfield definitions, and helpers like `getMemoryOperandNo`, `getOperandBias`, `isPrefix`, `getSizeOfImm`, register classification helpers, and `needSIB`.
- Integration role: this header is the shared semantic contract for X86 MC consumers; many files in this subset inspect `TSFlags` through these helpers instead of duplicating encoding knowledge.
- Risks/study notes: the header is effectively ABI for internal X86 MC code. Any enum reorder or TSFlag reinterpretation would ripple widely. Many helpers assume generated opcode/register ranges are contiguous and enforce that with `static_assert`s.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ELFObjectWriter.cpp`
- Purpose: maps X86 fixups/specifiers to ELF relocation types for x86-32, x86-64, and IAMCU, and decides when relocations must remain symbol-based.
- Important symbols: `X86ELFObjectWriter`, internal relocation-type enums, `getType64`, `getRelocType64`, `getRelocType32`, `getRelocType`, `needsRelocateWithSymbol`.
- Behavior highlights: rewrites certain TLS/GOT-related specifiers into TLS symbol types, distinguishes signed vs unsigned 32-bit relocations, handles relaxable GOTPCREL/GOTTPOFF/TLSDESC variants, and respects `TargetOptions.X86RelaxRelocations` for back-compatibility.
- Integration role: consumed by `createX86ELFObjectWriter`; depends on X86 fixup kinds and X86 MC symbol specifiers to produce final ELF relocation codes.
- Risks/study notes: many unsupported combinations intentionally `reportError` or `llvm_unreachable`; correctness depends on exact pairing of fixup kind, specifier, machine type, and PC-relative state, so new fixups/specifiers must be wired here explicitly.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.cpp`
- Purpose: implements MC-level encoding-size optimizations by rewriting opcodes/operands to shorter or otherwise preferred encodings.
- Important symbols: `optimizeInstFromVEX3ToVEX2`, `optimizeShiftRotateWithImmediateOne`, `optimizeVPCMPWithImmediateOneOrSix`, `optimizeMOVSX`, `optimizeINCDEC`, `optimizeMOV`, `optimizeToFixedRegisterOrShortImmediateForm`, and long/short-immediate opcode lookup helpers.
- Behavior highlights: can commute or rewrite VEX instructions to VEX2-friendly forms, fold immediates of `1` into dedicated shift/rotate opcodes, specialize vector compare immediates into mnemonic-specific opcodes, replace `movsx` with `cbw/cwde/cdqe`, use 1-byte `inc/dec` outside 64-bit mode, collapse accumulator-address forms, and choose short immediates when legal.
- Integration role: provides target-specific code-size optimization hooks likely used by encoding/emission paths before final bytes are produced.
- Risks/study notes: transformations are highly opcode-table-driven and mode-sensitive; some optimizations change operand order or opcode families, so any mismatch with descriptor semantics would silently change emitted code.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.h`
- Purpose: declares the X86 MC encoding optimization entry points.
- Important symbols: function declarations for VEX shrinking, immediate folding, MOVSX/INCDEC/MOV specialization, accumulator/short-immediate optimization, and long/short immediate opcode mapping.
- Integration role: lightweight public interface for other X86 MC code to request encoding rewrites without pulling implementation details.
- Risks/study notes: the API is purely mutation-based on `MCInst`, so callers must understand that these helpers may rewrite opcode identity and operand layout in place.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimizationForImmediate.def`
- Purpose: macro table describing long-immediate to short-immediate opcode pairs for encoding optimization and “relaxation” of immediates.
- Important symbols/config: `ENTRY(LONG, SHORT)` rows, plus helper macros that expand variants for `_EVEX`, `_NF`, `_ND`, and `_NF_ND` opcode families.
- Integration role: included multiple times by `X86EncodingOptimization.cpp` to generate both long->short and short->long lookup switches, keeping the opcode table centralized.
- Risks/study notes: despite the comment wording, this is not generic instruction relaxation logic; it is specifically an immediate-form mapping table. Any missing variant here blocks size optimization for that opcode family.

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86FixupKinds.h`
- Purpose: declares X86-specific target fixup kinds beyond generic `MCFixup` kinds.
- Important symbols: `reloc_riprel_4byte` family, signed 4-byte relaxable/non-relaxable fixups, `_GLOBAL_OFFSET_TABLE_` fixup, `reloc_branch_4byte_pcrel`, and range markers `LastTargetFixupKind` / `NumTargetFixupKinds`.
- Integration role: these enums are consumed by the asm backend and ELF object writer to assign fixup metadata and final relocation types.
- Risks/study notes: the distinctions among relaxable, `movq_load`, `rex2`, and `evex` variants matter later for relocation selection and linker relaxation behavior; adding new relocation encodings requires synchronized updates across backend/object-writer code.
