## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64LoadStoreOptimizer.cpp`
- Purpose: post-register-allocation MIR peephole pass that rewrites AArch64 loads/stores into cheaper forms: pair ops (`LDP/STP`), widened zero stores, folded pre/post-index writebacks, folded reg+const-index forms, and load-from-store forwarding. It explicitly runs after prologue/epilogue insertion and CFI emission, so unwind-order constraints dominate the implementation.
- Important symbols/config: `AArch64LoadStoreOpt` is the implementation; `AArch64LoadStoreOptLegacy` and `AArch64LoadStoreOptPass` expose legacy/new PM entrypoints. Tuning knobs are hidden `cl::opt`s: `LdStLimit`, `UpdateLimit`, `LdStConstLimit`, `EnableRenaming`. `STATISTIC`s and `DEBUG_COUNTER(RegRenamingCounter)` track/limit behavior. `LdStPairFlags` carries merge direction, sign-extension handling, and optional physical-register rename state.
- Dependencies: heavy use of `AArch64InstrInfo`, `AArch64Subtarget`, `AArch64FunctionInfo`, `AliasAnalysis`, `LiveRegUnits`, `MachineInstrBuilder`, and target opcode tables. Many helpers encode AArch64-specific opcode mappings (`getMatchingPairOpcode`, `getPreIndexedOpcode`, `getPostIndexedOpcode`, `getBaseAddressOpcode`).
- Integration role: block-local optimizer in backend codegen, preserving CFG while mutating MIR after RA. It consults subtarget feature flags (`disable-ldp/stp`, alignment-only modes, strict-align, endianness, MTE tagging, Windows CFI) and updates debug-instr substitutions when merged loads change value provenance.
- Risks: correctness is constrained by alias checks, live physreg tracking, kill-flag repair, and not reordering `FrameSetup/FrameDestroy`/CFI-sensitive instructions. Notable conservative bailouts include calls, base-reg clobbers, SP/MTE cases, Windows unwind cases, big-endian load-from-store, and offset/alignment range limits. Comments also note known invalid KILL-marker situations after store pairing.
- Study notes: main flow is `optimizeBlock`, which runs five passes in order: load-from-store promotion, narrow zero-store merge, pair formation, writeback merge, const-index merge. The most complex routines are `findMatchingInsn` and `mergePairedInsns`; they are where register renaming, alias screening, offset normalization, debug substitution, and SVE fill/spill special cases converge.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64LowerHomogeneousPrologEpilog.cpp`
- Purpose: lowers `HOM_Prolog`/`HOM_Epilog` pseudos into either explicit save/restore sequences or outlined helper calls/functions for homogeneous prologue/epilogue handling.
- Important symbols/config: `FrameHelperSizeThreshold` decides when outlining is worthwhile. `AArch64LowerHomogeneousPrologEpilogImpl` walks all machine functions in a module. `FrameHelperType` distinguishes prolog, prolog-with-frame-setup, epilog, and epilog-tail helpers. `getFrameHelperName`, `createFrameHelperMachineFunction`, and `getOrCreateFrameHelper` synthesize helper functions on demand.
- Dependencies: uses `MachineModuleInfo` because it creates real IR `Function`s plus corresponding `MachineFunction`s; relies on `AArch64InstrInfo`, `AArch64InstPrinter` for helper naming, and raw `BuildMI` emission of `STP/STR`, `LDP/LDR`, `BL`, `TCRETURNdi`, `RET`, `ADDXri`.
- Integration role: module-level lowering pass that bridges pseudo-MIR and final frame code shape. It preserves `MachineModuleInfo` and operates before final assembly emission so generated helper functions become regular codegen artifacts.
- Risks: helper eligibility is intentionally narrow. It refuses many cases: no `LR` save, live `X16` across epilog helpers, missing trailing `RET_ReallyLR` for tail helpers, small save/restore sequences, and some unpaired-reg assumptions are only guarded by asserts. The pass also depends on implicit operands/defs being copied correctly from pseudos.
- Study notes: `lowerProlog` and `lowerEpilog` are the core. The helper code layout is visible in comments and in `emitStore`/`emitLoad`; these helpers are a good entry point for understanding stack layout conventions and how FP/LR handling is split between caller site and outlined routine.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MCInstLower.cpp`
- Purpose: converts AArch64 `MachineInstr`/`MachineOperand` objects into MC-layer `MCInst`/`MCOperand` forms for assembly/object emission.
- Important symbols/config: `AArch64MCInstLower` implements symbol lowering per object format (`lowerSymbolOperandMachO`, `...ELF`, `...COFF`) plus operand lowering and final instruction lowering. `EnableAArch64ELFLocalDynamicTLSGeneration` affects ELF TLS lowering behavior.
- Dependencies: tied to `AsmPrinter`, `MCContext`, `MCExpr`/`MCSpecifierExpr`, `MachineModuleInfoCOFF`, `AArch64FunctionInfo`, triple/object-format logic, and AArch64 target flags (`AArch64II::*`, `AArch64::*` specifier bits).
- Integration role: last-stage backend lowering before streamer output. It is where AArch64 target flags become concrete relocation/specifier expressions, and where target/OS ABI quirks are encoded.
- Risks: object-format behavior is dense and easy to regress. Visible high-risk areas are ARM64EC COFF name aliasing/import handling, ELF TLS model selection plus signed-GOT interaction, and silent dropping of implicit operands/regmasks. `CATCHRET`/`CLEANUPRET` are normalized to plain `RET`, so EH lowering assumptions matter upstream.
- Study notes: the best reading path is `Lower` -> `lowerOperand` -> `LowerSymbolOperand` -> format-specific helpers. The COFF/ARM64EC path is especially ABI-specific; the ELF path shows how `AArch64FunctionInfo` state feeds relocation selection.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MCInstLower.h`
- Purpose: declares the `AArch64MCInstLower` interface used by the AArch64 asm printer path.
- Important symbols/config: class stores `MCContext &Ctx` and `AsmPrinter &Printer`; public API is `lowerOperand`, `Lower`, symbol-lowering helpers, and symbol lookup helpers. `Triple TargetTriple` is declared but not initialized or used in the visible implementation.
- Dependencies: forward-declares LLVM MC/codegen classes and includes `GlobalValue`, `Compiler.h`, and `Triple.h`.
- Integration role: lightweight boundary between MIR and MC layers; consumers only need this header to request operand/instruction lowering.
- Risks: the unused `TargetTriple` member suggests stale state or an incomplete refactor; if intended for caching, current implementation ignores it and re-queries from `Printer`.
- Study notes: pair this header with the `.cpp`; there is little standalone logic here beyond API shape.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MIPeepholeOpt.cpp`
- Purpose: SSA-form MIR peephole pass that replaces multi-instruction patterns with cheaper or more canonical AArch64 sequences, especially around immediates, redundant zero-extends, lane inserts, identical-input selects, and 32-bit aliases.
- Important symbols/config: `AArch64MIPeepholeOptImpl` owns the logic. Reusable machinery is centered on templated `splitTwoPartImm`, with pluggable split/build callbacks. Key transforms are implemented in `visitORR`, `visitINSERT`, `visitADDSUB`, `visitADDSSUBS`, `visitINSviGPR`, `visitINSvi64lane`, `visitFMOVDr`, `visitUBFMXri`, and `visitCopy`.
- Dependencies: uses `AArch64ExpandImm`, `AArch64AddressingModes`, `MachineLoopInfo`, `MachineRegisterInfo`, `AArch64InstrInfo`, and register-class queries. The loop-invariance check in `checkMovImmInstr` avoids pessimizing loop bodies.
- Integration role: local MIR simplifier that preserves CFG and assumes SSA. It fires before lowering away virtual-register structure, making use-def chains and register classes central to its reasoning.
- Risks: many transforms rely on `getUniqueVRegDef`, one-use properties, and exact opcode forms; they will silently bail in less-structured MIR. Some rewrites materialize explicit instructions to preserve zeroing semantics (`FMOVSWr`, `FMOVXDr`) or NZCV behavior, so flag/liveness correctness is subtle. The pass assumes real AArch64 semantics only for non-generic opcodes.
- Study notes: the immediate-splitting framework is the core abstraction. Read `checkMovImmInstr` and `splitTwoPartImm` first, then the per-op visitors. The pass comment block is unusually complete and maps directly to the implemented cases.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.cpp`
- Purpose: implements AArch64-specific per-function metadata initialization, MIR YAML projection, and policy helpers for return-address signing, shadow call stack, unwind info, stack probing, and ELF signed GOT.
- Important symbols/config: YAML bridge helpers (`yaml::AArch64FunctionInfo`, `initializeBaseYamlFields`), constructor logic for `AArch64FunctionInfo`, and policy helpers like `shouldSignReturnAddress`, `needsShadowCallStackPrologueEpilogue`, `needsDwarfUnwindInfo`, `needsAsyncDwarfUnwindInfo`. Helper functions parse function/module attributes such as `sign-return-address`, `sign-return-address-key`, `ptrauth-returns`, `stack-probe-size`, `probe-stack`, and module flag `ptrauth-elf-got`.
- Dependencies: `AArch64Subtarget`, `AArch64InstrInfo`, LLVM IR attributes/metadata, `MCAsmInfo`, and frame info queries for LR spill detection.
- Integration role: initializes target-specific function state consumed throughout AArch64 backend passes, including MC lowering, frame lowering, and security/unwind codegen.
- Risks: behavior is highly attribute- and target-dependent. Windows defaults differ for return-address key and stack probing; ELF signed GOT depends on a module flag; async unwind is disabled for `minsize` due to missing epilogue coverage. Fatal errors are used for unsupported probe kinds or missing `x18` reservation under shadow call stack.
- Study notes: constructor plus `GetSignReturnAddress`/`ShouldSignWithBKey`/`hasELFSignedGOTHelper` explain most of the target policy encoded here. The lazy caching in `needsDwarfUnwindInfo` and `needsAsyncDwarfUnwindInfo` is worth noting.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.h`
- Purpose: declares the full AArch64-specific `MachineFunctionInfo` payload and its accessors, covering stack layout, varargs, SVE/SME state, outlining metadata, linker optimization hints, pointer authentication, unwind needs, and more.
- Important symbols/config: `AArch64FunctionInfo` is large and stateful. Notable fields include callee-save sizes, SVE split-stack accounting, red-zone state, tagged-base-pointer info, return-address signing flags, BTI/PAuthLR flags, Swift async context, stack probing, SME attributes, LOH containers, and jump-table metadata. `SignReturnAddress` enum and nested `MILOHDirective` structure are key public types.
- Dependencies: includes MIR YAML mapping, calling-convention lowering, frame info, linker optimization hints, `AArch64SMEAttributes`, and `AArch64Subtarget`. Several methods rely on target register/frame conventions encoded elsewhere.
- Integration role: central shared state object for many AArch64 passes. The API surface exposes both mutable construction-time decisions and query helpers used later in frame lowering, asm printing, TLS lowering, and MIR serialization.
- Risks: this class caches many derived facts and mixes mandatory, optional, and lazily computed state. Call order matters for setters/getters guarded by asserts (`HasCalleeSavedStackSize`, SVE sizes, etc.). The fallback recomputation path in `getCalleeSavedStackSize(const MachineFrameInfo&)` assumes PEI-assigned offsets and default stack IDs.
- Study notes: read fields in thematic groups: stack/varargs, SVE/SME, security/unwind, LOH/jump tables. The YAML section at the bottom shows which subset is serialized into MIR tests.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.cpp`
- Purpose: customizes post-RA scheduling tie-breaking so certain AArch64 stores are emitted in ascending address order when safe.
- Important symbols/config: `needReorderStoreMI` recognizes `STRQ/STURQ/STPQ` cases, gated by subtarget `isStoreAddressAscend()` for single Q stores and requiring immediate offsets. `mayOverlapWrite` computes byte offsets and detects overlap for stores with the same base.
- Dependencies: depends on `AArch64InstrInfo` memory helpers and `AArch64Subtarget`; plugs into generic scheduler infrastructure via `AArch64PostRASchedStrategy::tryCandidate`.
- Integration role: a small target-specific refinement on top of `PostGenericScheduler`, affecting only candidate choice, not dependence construction.
- Risks: it only handles a narrow opcode subset and assumes offset-operands are immediate. Overlap logic is conservative when bases differ and special-cases paired stores via doubled scale.
- Study notes: this file is intentionally tiny; read it together with the header and the generic `PostGenericScheduler` contract.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.h`
- Purpose: declares the AArch64 post-RA scheduling strategy wrapper.
- Important symbols/config: `AArch64PostRASchedStrategy` subclasses `PostGenericScheduler` and overrides only `tryCandidate`.
- Dependencies: only includes `MachineScheduler.h`.
- Integration role: thin declaration layer enabling AArch64 target code to instantiate the custom strategy.
- Risks: none visible beyond the behavior implemented in the `.cpp`.
- Study notes: all substantive logic lives in the implementation file.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.cpp`
- Purpose: defines AArch64 macro-fusion predicates for the machine scheduler DAG mutation, keeping fuse-friendly instruction pairs adjacent.
- Important symbols/config: a set of pattern predicates model microarchitectural fusion opportunities: arithmetic+`Bcc`, arithmetic+`CBZ/CBNZ`, AES pairs, crypto+`EOR`, `ADRP+ADD`, literal materialization (`MOVZ/MOVK`), address-gen+load/store, compare+`CSEL`/`FCSEL`/`CSET`, arithmetic-logic chaining, and `(A±B)±1`. `shouldScheduleAdjacent` dispatches these predicates based on subtarget feature bits like `hasCmpBccFusion`, `hasFuseAES`, `hasFuseAddress`, etc.
- Dependencies: `AArch64Subtarget`, `AArch64InstrInfo`, generic `MacroFusion` infrastructure, and scheduler mutation APIs.
- Integration role: target-specific scheduler heuristic generator; `createAArch64MacroFusionDAGMutation()` hands the predicate to LLVM’s generic macro-fusion DAG mutation builder.
- Risks: correctness is mostly performance-facing, but predicates are detail-sensitive: many reject shifted/extended-register forms or require specific destination registers (`WZR/XZR`). Overly broad matches could hurt scheduling; overly narrow matches lose fusion opportunities.
- Study notes: the file is organized as a library of pair predicates. Each predicate is readable in isolation, and comments usually describe the intended fused pattern directly.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MacroFusion.h`
- Purpose: declares the factory for the AArch64 macro-fusion DAG mutation.
- Important symbols/config: single API `createAArch64MacroFusionDAGMutation()`, with a note that callers must explicitly add the mutation to the scheduler setup.
- Dependencies: `MachineScheduler.h`.
- Integration role: public hook from target-machine scheduler construction into the fusion predicates defined in the `.cpp`.
- Risks: no logic here; effectiveness depends entirely on target-machine code actually installing the mutation, as the header comment notes.
- Study notes: use this file as the entrypoint name only; the fusion policy itself is entirely in `AArch64MacroFusion.cpp`.
