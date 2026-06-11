## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.td`
Purpose: main SPARC TableGen instruction description. It defines feature predicates, operand/parser/decoder plumbing, SelectionDAG node types, reusable multiclasses for load/store/ALU families, concrete V8/V9/VIS/TLS/tail-call/atomic/FP instructions, and non-instruction lowering patterns.

Important symbols/configuration: `Is32Bit`/`Is64Bit`/`HasV9`/`HasVIS*`/`HasUA2005`/`HasOSA2011` gate emission and asm acceptance; `sparc_ptr_rc` and `ptr_op` switch pointer register class by hwmode; `simm13Op`, `MEMrr`, `MEMri`, branch/call targets, ASI/Membar/Prefetch tags define operand encoding/parsing; `SPcmp*`, `SPbr*`, `SPselect*`, `call`, `tailcall`, `tls*`, `load_gdop` are target DAG nodes. Reusable multiclasses like `F3_12`, `Load`, `Store`, `LoadASI`, `StoreASI` keep instruction families consistent.

Dependencies/integration: depends on `SparcInstrFormats.td` and included extensions `SparcInstr64Bit.td`, `SparcInstrVIS.td`, `SparcInstrUAOSA.td`, `SparcInstrCrypto.td`, `SparcInstrAliases.td`. Parser/encoder/decoder hooks named here must exist in C++ asm parser / disassembler / code emitter. Subtarget predicates map directly to `SparcSubtarget` getters.

Risks: dense predicate layering means feature mismatches can silently expose wrong mnemonics or patterns; many asm-only instructions (`LoadASI`, `StoreASI`, CASA variants, SMAC/UMAC comments) are not fully hooked to generic lowering; atomic fence lowering differs sharply between V8 and V9; frame/imm materialization patterns assume exact `HI22/LO10/HIX22/LOX10` semantics. Delayed-slot, compare glue, and pseudo custom inserters are easy places for backend regressions.

Study notes: read top-to-bottom as backend contract layers: predicates and operands first, then DAG node vocabulary, then multiclass templates, then concrete instructions, then fallback lowering patterns. Pay attention to comments around errata (`FSQRTS`, `FDIVS`), V8/V9 split, TLS, and atomics; they explain why some patterns are intentionally indirect.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrUAOSA.td`
Purpose: adds UltraSPARC Architecture 2005/2007 and Oracle SPARC Architecture 2011 extension instructions on top of the base SPARC instruction set.

Important symbols/configuration: `UA2005RegWin` models register-window management ops (`ALLCLEAN`, `INVALW`, `NORMALW`, `OTHERW`); `FourOp` models 4-register fused FP ops; `F2_56` defines compare-and-branch forms for OSA2011 `CWBCOND`/`CXBCOND`. Predicates `HasUA2005`, `HasUA2007`, `HasOSA2011` strictly gate availability.

Dependencies/integration: relies on base format classes like `F3_1`, `F3_4`, `F2_5`, `F2_6` from the included instruction-format definitions in the main SPARC TableGen flow. UA2007 FMA instructions have explicit DAG patterns mapping `any_fma` and sign variants to machine instructions, so ISel can exploit them when the feature is enabled.

Risks: only UA2007 gets lowering patterns; OSA2011 FP multiply-add variants are defined asm/MC-side but not visibly selected here from generic DAGs. Sign-sensitive FMA patterns are pattern-order-sensitive and may miss semantically equivalent forms not written exactly as `fneg(any_fma(...))`.

Study notes: this file is small but important for feature deltas. Focus on which instructions are merely encodable versus actually pattern-selected.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrVIS.td`
Purpose: defines VIS, VIS2, and VIS3 SIMD/media-style SPARC extensions plus a small set of FP-immediate and bitcast/arith lowering patterns.

Important symbols/configuration: `VISInstFormat` and helper classes (`VISInst`, `VISInst0/1/2/D`, `VISInstID`) abstract the common VIS encoding. Predicate blocks group VIS1 (`HasVIS`), VIS2 (`HasVIS2`), and VIS3 (`HasVIS3`) instructions. Pattern leaves `fpimm0`, `fpnegimm0`, `fpimmhalf`, `fpnegimmhalf` enable materialization and half-sum/sub idioms.

Dependencies/integration: integrates into the base SPARC instruction set via inclusion from `SparcInstrInfo.td`. Uses base SPARC integer/FP instructions in composite VIS3 patterns, e.g. `SETHIi`, `SLLXri`, `ADDri`, `UMULXHI`, `SUBrr`, `ANDrr`, `SRAXri`, and V9-only moves for bitcasts.

Risks: many VIS instructions are exposed only as encodings with no generic DAG patterns, so vector codegen coverage is partial. Comments explicitly state LLVM does not yet really use VIS for vector register TTI/costing. Some patterns are ad hoc, e.g. signed high-multiply expansion and FP immediate synthesis, which are sensitive to legalization and type-width assumptions.

Study notes: treat this as an augmentation layer, not a full vector backend. The most useful parts for codegen behavior are the VIS3 patterns for `ctlz`, bitcasts, negated FP ops, and halve-by-0.5 idioms.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.cpp`
Purpose: out-of-line definitions for SPARC per-function machine info.

Important symbols/configuration: `anchor()` forces a vtable anchor; `clone` forwards to `DestMF.cloneInfo<SparcMachineFunctionInfo>(*this)`.

Dependencies/integration: pairs with `SparcMachineFunctionInfo.h` and plugs into `SparcTargetMachine::createMachineFunctionInfo`. Cloning matters for MIR duplication and passes that copy machine functions.

Risks: minimal logic here; correctness depends on the header fields being trivially copyable/valid under default clone semantics.

Study notes: this file is only the ownership/lifetime glue; the real semantics are in the header fields and users elsewhere.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.h`
Purpose: declares SPARC-specific per-`MachineFunction` state used during lowering and frame/call handling.

Important symbols/configuration: fields are `GlobalBaseReg`, `VarArgsFrameOffset`, `SRetReturnReg`, and `IsLeafProc`. Constructors zero-initialize all fields. Accessors expose setters/getters, and `clone` is overridden.

Dependencies/integration: derives from `MachineFunctionInfo`; created by `SparcTargetMachine`. `GlobalBaseReg` likely supports PIC/global base logic, `VarArgsFrameOffset` supports varargs lowering, `SRetReturnReg` supports struct return ABI, and `IsLeafProc` feeds frame/call decisions.

Risks: this class carries ABI-relevant state but does not enforce invariants. Callers must set the fields consistently; otherwise frame layout or return handling can silently diverge.

Study notes: use this as a checklist of SPARC backend per-function state. It is intentionally small, suggesting most target state lives in `SparcSubtarget`, frame lowering, or instruction lowering.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcPrefetchTags.td`
Purpose: table-driven definition of symbolic SPARCv9 prefetch tag operands.

Important symbols/configuration: `PrefetchTag` has `Name` and `Encoding`; `PrefetchTagsList` is a `GenericTable` keyed by encoding; `lookupPrefetchTagByName` provides reverse lookup by string. Entries include `n_reads`, `one_read`, `page`, `unified`, and strong variants.

Dependencies/integration: feeds generated lookup code used by asm parsing/printing of `PrefetchTag` operands declared in `SparcInstrInfo.td`. This is ABI/encoding-facing because the numeric tag values become instruction immediates.

Risks: table content must match assembler/parser semantics exactly; duplicate or wrong encodings would affect both textual assembly and disassembly interpretation.

Study notes: this is data, not behavior. The interesting part is the generated dual lookup path by name and encoding.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.cpp`
Purpose: implements SPARC register reservation, preserved-register masks, pointer register class selection, and frame-index elimination.

Important symbols/configuration: `ReserveAppRegisters` CLI flag optionally reserves `%g2-%g4`; constructor sets return-address register to `SP::O7` and caches `Is64Bit`. `getReservedRegs` reserves fixed ABI and special registers, pair aliases, non-V9 unaliased doubles, all `ASR1-ASR31`, and any subtarget-reserved registers. `eliminateFrameIndex` rewrites frame indices with small-immediate direct offsets or long-immediate sequences via reserved `%g1`; it also splits `STQFri`/`LDQFri` into paired `STDFri`/`LDDFri` when V9 hard-quad support is absent.

Dependencies/integration: depends on `SparcSubtarget`, `SparcFrameLowering`, generated register info, `TargetInstrInfo`, and helper immediate transforms like `HI22`, `LO10`, `HIX22`, `LOX10`. The frame rewrite logic assumes memory operands use `[base + simm13]` form.

Risks: `%g1` is globally reserved as a scratch workaround, which reduces allocatable registers and can become a hidden backend constraint. Long-offset materialization has separate positive/negative paths and typo-prone semantics; note the comment misspells “nonnegative” but logic is the real concern. The quad-float split path mutates the original instruction in place and depends on exact operand numbering/opcodes.

Study notes: `replaceFI` is the key routine. Read it together with SPARC simm13 limits and the register reservation policy to understand why `%g1` is unavailable.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.h`
Purpose: declares the SPARC `TargetRegisterInfo` implementation surface.

Important symbols/configuration: exposes overrides for callee-saved/preserved masks, reserved regs, pointer reg class, frame-index elimination, and frame register. Stores only one target-specific bit: `Is64Bit`.

Dependencies/integration: generated `SparcGenRegisterInfo.inc` provides most static metadata; this wrapper supplies dynamic policy driven by subtarget and ABI.

Risks: interface is small, so most subtlety is in the `.cpp`; callers expect these overrides to remain aligned with the generated register classes and instruction operand constraints.

Study notes: use this header mainly to locate the backend hooks SPARC customizes.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcRegisterInfo.td`
Purpose: canonical TableGen description of SPARC registers, subregisters, aliases, register classes, alt names, and DWARF numbers.

Important symbols/configuration: defines integer regs `G/O/L/I`, FP regs `F/D/Q`, coprocessor regs, state/ancillary/privileged regs, pair aliases like `G0_G1`, and subreg indices `sub_even`, `sub_odd`, `sub_even64`, `sub_odd64`. `ICC`, `FCC0-3`, `FSR`, `Y`, `ASR*`, `PSR/WIM/TBR`, and `PRRegs` expose control-state space. Register classes include `IntRegs`, `IntPair`, `I64Regs`, `FPRegs`, `DFPRegs`, `QFPRegs`, `FCCRegs`, argument register classes, and non-allocatable `ASRRegs`/`Coproc*`.

Dependencies/integration: feeds generated register info used by asm parsing, disassembly, allocation, calling convention lowering, and instruction operand typing. Comments note V8/V9 aliasing issues and that `I64Regs` is a stricter subclass of `IntRegs`.

Risks: register naming overlaps are delicate: `O6` is named `"sp"` and `I6` `"fp"`, ASR alt names can be accepted too broadly, and unaliased double registers exist only for V9-like environments. Class ordering affects allocation preferences and pair alignment assumptions.

Study notes: this is the register model root. The comments around double/quad FP aliasing and `ASR` alternate names explain several later backend quirks.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSchedule.td`
Purpose: declares itinerary classes and LEON2/3/4 processor itineraries for SPARC scheduling.

Important symbols/configuration: itinerary classes cover generic IU/FPU ops, memory ops, mul/div, traps, ldstub, FP mul/div/sqrt/moves, `smac/umac`, and `stod`. Functional units are `LEONIU` and `LEONFPU`. The three `ProcessorItineraries` blocks assign stage occupancy and latencies.

Dependencies/integration: referenced by instruction defs in `SparcInstrInfo.td` via `InstrItinClass` arguments. Machine scheduling is enabled in `SparcSubtarget`, so these latencies can influence post-isel scheduling on applicable CPUs.

Risks: itinerary-only scheduling is coarse and backend comments elsewhere mention errata/latency hazards not fully modeled here. If CPU features extend beyond LEON families, these tables may be incomplete for other cores visible in the same target.

Study notes: compare latencies across LEON2/3/4 for insight into why some instructions get workaround passes or why `IIC_fpu_fast_instr` is not universally “fast”.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.cpp`
Purpose: constructs SPARC-specific `SelectionDAGTargetInfo` using generated SDNode metadata.

Important symbols/configuration: includes `SparcGenSDNodeInfo.inc` and passes `SparcGenSDNodeInfo` into the base `SelectionDAGGenTargetInfo` constructor. Destructor is defaulted.

Dependencies/integration: paired with the header and used by `SparcSubtarget`. The generated SD node info corresponds to target DAG nodes declared in TableGen, especially in `SparcInstrInfo.td`.

Risks: very little handwritten logic; correctness is mostly generated-data integrity.

Study notes: this is the MC/codegen plumbing that lets generic SelectionDAG infrastructure know SPARC-specific node enums/descriptions.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSelectionDAGInfo.h`
Purpose: declares the SPARC-specific `SelectionDAGTargetInfo` wrapper.

Important symbols/configuration: includes generated SDNode enum definitions via `GET_SDNODE_ENUM`; exposes only constructor/destructor.

Dependencies/integration: referenced by `SparcSubtarget` as `TSInfo`. Generated enums must stay synchronized with TableGen node definitions.

Risks: none locally; semantic drift would come from generated node definitions, not this header.

Study notes: mostly a generated-enum anchor.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.cpp`
Purpose: implements SPARC subtarget feature parsing, default CPU selection, frame-size adjustment, libcall lowering setup, and scheduler enablement.

Important symbols/configuration: `initializeSubtargetDependencies` defaults CPU to `v9` for `sparcv9` triples else `v8`, parses features, force-enables `Feature64Bit` if triple is SPARC64, and disables `UsePopc` unless `IsV9`. `initLibcallLoweringInfo` maps unsupported `f128` operations to SPARC runtime libcalls, with separate 64-bit hard-float vs 32-bit hard-float symbol sets. `getAdjustedFrameSize` encodes ABI frame rules: 64-bit adds 128-byte register window spill area and 16-byte alignment; 32-bit adds 92 bytes minimum ABI frame and 8-byte alignment.

Dependencies/integration: depends on generated subtarget info, `SparcSelectionDAGInfo`, `TargetRegistry`, `MathExtras`, and the runtime library enum space. The feature getters defined here are used heavily in TableGen predicates.

Risks: forced 64-bit enablement from triple can override feature-string expectations; `UsePopc` is manually sanitized after feature parsing. ABI frame calculations are target-critical and easy to break if callers double-account outgoing arg space.

Study notes: this file is the semantic source for most predicate names seen in TableGen. The frame-size comment is especially useful for understanding later frame lowering/register window behavior.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.h`
Purpose: declares the SPARC `TargetSubtargetInfo` subclass and its owned backend components.

Important symbols/configuration: stores a `ReserveRegister` bitvector, generated boolean feature fields via `GET_SUBTARGETINFO_MACRO`, and owned `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`. Exposes getters for all major target hooks, `ParseSubtargetFeatures`, `initializeSubtargetDependencies`, `getStackPointerBias`, `isRegisterReserved`, and `getAdjustedFrameSize`.

Dependencies/integration: central glue point between generated feature bits, instruction info, lowering, scheduling, and register reservation. `getStackPointerBias` documents the 64-bit biased stack convention (`2047`).

Risks: `ReserveRegister` is visible to register info but no mutators are shown here beyond subtarget initialization; any hidden writers elsewhere become important. Generated feature fields are raw booleans, so manual post-processing in `.cpp` must remain consistent.

Study notes: this header is the map of SPARC backend ownership. It is worth pairing with `SparcInstrInfo.td` predicate names and `SparcRegisterInfo.cpp` reservation checks.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.cpp`
Purpose: target-machine entry point for SPARC codegen, target registration, per-function subtarget caching, code model selection, machine-function-info creation, and pass pipeline configuration.

Important symbols/configuration: `LLVMInitializeSparcTarget` registers `sparc`, `sparcv9`, and `sparcel` target machines plus SPARC passes. `getEffectiveRelocModel` defaults to `Static`; `getEffectiveSparcCodeModel` enforces no `Tiny`/`Kernel`, uses `Large` for JIT 64-bit, else `Small`/`Medium` based on PIC and bitness. `getSubtargetImpl` keys cache by `CPU + FS`, folds function attrs (`target-cpu`, `tune-cpu`, `target-features`, `use-soft-float`) into subtarget creation. `SparcPassConfig` adds atomic expansion, DAG ISel, optional branch relaxation, delay-slot filler, and several LEON errata/workaround passes.

Dependencies/integration: depends on `SparcMachineFunctionInfo`, `SparcTargetObjectFile`, `SparcTTI`, legacy pass IDs/factories, and target registration APIs. Pass ordering is backend-defining, especially delay slots before load/NOP/rounding/divsqrt fixups.

Risks: subtarget map key ignores `TuneCPU` in the cache key even though it is parsed, so functions differing only by `tune-cpu` could share a subtarget instance incorrectly based on visible code. Pre-emit pass sequencing is delicate and ABI/codegen-visible. Code-model policy hard-fails unsupported models instead of degrading.

Study notes: this is the best high-level backend pipeline summary in the subset. The attribute-driven subtarget creation and pass list are the main practical takeaways.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.h`
Purpose: declares the base SPARC target machine plus V8/V9/little-endian subclasses.

Important symbols/configuration: base class owns `TLOF` and `SubtargetMap`, overrides subtarget lookup, pass-config creation, object-file lowering, TTI, and machine-function-info creation. Derived classes are thin ABI/target identity wrappers with `anchor()`s.

Dependencies/integration: instantiated from target-registration code in `SparcTargetMachine.cpp` and consumed by LLVM target selection infrastructure.

Risks: most logic is in the `.cpp`; header mainly exposes lifetime and override structure.

Study notes: useful for seeing that SPARC shares one implementation with three target identities.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetObjectFile.cpp`
Purpose: customizes SPARC ELF object-file lowering for typeinfo references used in EH data.

Important symbols/configuration: `getTTypeGlobalReference` special-cases `DW_EH_PE_pcrel` to create or record a `.DW.stub` symbol and return an `MCSpecifierExpr` with `ELF::R_SPARC_DISP32`. Non-PC-relative cases delegate to the generic ELF implementation.

Dependencies/integration: depends on `MachineModuleInfoELF`, stub emission bookkeeping, `TargetMachine::getSymbol`, and ELF relocation definitions. It is part of object emission, not instruction selection.

Risks: pcrel EH/typeinfo references rely on stub creation side effects in `MachineModuleInfoELF`; mismatches here would show up as linker/exception metadata failures rather than obvious codegen errors.

Study notes: this is one of the few places where SPARC backend customizes relocation flavor directly for C++ EH metadata.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetObjectFile.h`
Purpose: declares the SPARC ELF object-file lowering subclass.

Important symbols/configuration: only overrides `Initialize` and `getTTypeGlobalReference`.

Dependencies/integration: used by `SparcTargetMachine` via `SparcELFTargetObjectFile`.

Risks: none local.

Study notes: header mirrors the narrow customization scope shown in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.cpp`
Purpose: provides SPARC-specific target transform info for popcount and register-file characteristics.

Important symbols/configuration: `getPopcntSupport` returns fast hardware only if subtarget `usePopc()` is true. `getRegisterClassForType` distinguishes scalar float/double, fp128, vector, and general-purpose classes. `getNumberOfRegisters` reports 26 GPRs after discounting reserved special registers, 32 FPRs, 16 FP128 registers, and 0 vector registers. `getRegisterBitWidth` reports scalar width as 64 or 32 by ABI and zero vector width.

Dependencies/integration: consumed by mid-end cost modeling and vectorization heuristics through `SparcTTIImpl`. Comments explicitly admit VIS vector capabilities are not yet modeled as usable vector registers.

Risks: returning zero vector capacity/width effectively disables many vector optimizations even when VIS exists. The 26-GPR estimate is a heuristic and may diverge from actual reserve policy under `sparc-reserve-app-registers`.

Study notes: this file documents current optimizer-facing limitations more than hardware capability.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.h`
Purpose: declares the SPARC TTI implementation.

Important symbols/configuration: stores `ST` and `TLI`, defines register-class enum `GPRRC/FPRRC/FP128RRC/VRRC`, and overrides popcount/register queries. `getPartialReductionCost` always returns invalid cost.

Dependencies/integration: instantiated by `SparcTargetMachine::getTargetTransformInfo`.

Risks: explicit invalid partial-reduction cost means the generic optimizer should not assume a supported cost model there; vector reductions remain effectively unmodeled.

Study notes: header makes the intended scope clear: a narrow TTI shim, not a full custom cost model.

## `sources/llvm-project/llvm/lib/Target/Sparc/TargetInfo/CMakeLists.txt`
Purpose: build rule for the SPARC target-info component.

Important symbols/configuration: defines `LLVMSparcInfo` from `SparcTargetInfo.cpp`, linking only `MC` and `Support`, and adds it to the `Sparc` component.

Dependencies/integration: this is the lightweight target-registration library used before full codegen/MC pieces are pulled in.

Risks: minimal; build dependency omissions would surface at link time.

Study notes: confirms target-info is intentionally isolated from codegen.

## `sources/llvm-project/llvm/lib/Target/Sparc/TargetInfo/SparcTargetInfo.cpp`
Purpose: registers the SPARC target triples and exposes singleton `Target` objects.

Important symbols/configuration: `getTheSparcTarget`, `getTheSparcV9Target`, `getTheSparcelTarget` each return a static `Target`. `LLVMInitializeSparcTargetInfo` registers `Triple::sparc`, `Triple::sparcv9`, and `Triple::sparcel` with names `"sparc"`, `"sparcv9"`, `"sparcel"`.

Dependencies/integration: consumed by target registry initialization and by later target-machine registration in `SparcTargetMachine.cpp`.

Risks: the user-visible names and triple mappings are ABI/toolchain-facing; mistakes here break target lookup across the toolchain.

Study notes: this is the minimal entry point for making the target discoverable.

## `sources/llvm-project/llvm/lib/Target/Sparc/TargetInfo/SparcTargetInfo.h`
Purpose: declares the SPARC `Target` singleton accessors.

Important symbols/configuration: only three functions: `getTheSparcTarget`, `getTheSparcV9Target`, `getTheSparcelTarget`.

Dependencies/integration: included by target-registration and consumers needing target handles.

Risks: none local.

Study notes: pure declaration file.

## `sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/CMakeLists.txt`
Purpose: build rule for the SystemZ assembly parser component.

Important symbols/configuration: builds `LLVMSystemZAsmParser` from `SystemZAsmParser.cpp`, linking `MC`, `MCParser`, `Support`, `SystemZDesc`, and `SystemZInfo`, and adds it to the `SystemZ` component.

Dependencies/integration: parser sits on top of MC target description and target info.

Risks: build-only metadata.

Study notes: useful for understanding parser layering: it depends on descriptors, not full codegen.

## `sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/SystemZAsmParser.cpp`
Purpose: full SystemZ target asm parser supporting GNU and HLASM dialects, custom operand classes, `.insn`, `.machine`, `.gnu_attribute` directives, target-feature-aware instruction matching, and operand validation.

Important symbols/configuration: `SystemZOperand` models token/reg/imm/TLS-imm/mem operands and exposes TableGen matcher helpers. `RegisterKind`/`MemoryKind` encode operand space. `SystemZAsmParser` handles dialect-sensitive register parsing, address parsing for multiple memory forms (`BD*`, `LXA`), PC-relative immediates with optional TLS call markers, HLASM label rules, and instruction emission through generated matcher tables. `.machine push/pop` manipulates a feature-bitset stack; `.insn` uses `InsnMatchTable` to parse format-driven raw encodings.

Dependencies/integration: depends on generated asm matcher (`SystemZGenAsmMatcher.inc`), MC layer, GNU/HLASM asm info, target streamer, and `SystemZMC` register tables. It bridges textual assembly into MCInsts with target-feature checks and symbolic/TLS operand construction.

Risks: this file is extremely stateful and dialect-dependent. Address parsing has many special cases around integer-vs-register ambiguity, vector indexing, and base/index semantics that differ between GNU and HLASM. The matcher temporarily sets all features available to discover custom parsers, so error quality depends on later validation. `.machine` cache/stack handling and HLASM comment/label rules are easy places for subtle parser regressions.

Study notes: read in layers: operand model first, then register/address parsing, then directives, then instruction matching. The best mental model is “generated matcher plus a large handwritten pre-parser for ambiguous SystemZ syntax”.

## `sources/llvm-project/llvm/lib/Target/SystemZ/CMakeLists.txt`
Purpose: top-level build script for the SystemZ target.

Important symbols/configuration: declares the `SystemZ` component group with JIT, sets `LLVM_TARGET_DEFINITIONS`, generates all major TableGen outputs, builds `SystemZCodeGen` from a long source list, links analysis/codegen/MC/target parser/etc., and adds `AsmParser`, `Disassembler`, `MCTargetDesc`, and `TargetInfo` subdirectories.

Dependencies/integration: this is the build graph root for SystemZ codegen and MC support.

Risks: build-only, but it reveals which generated artifacts and subsystems exist in the target.

Study notes: good orientation file for SystemZ backend scope and generated outputs.

## `sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/CMakeLists.txt`
Purpose: build rule for the SystemZ disassembler component.

Important symbols/configuration: builds `LLVMSystemZDisassembler` from `SystemZDisassembler.cpp`, linking `MC`, `MCDisassembler`, `Support`, `SystemZDesc`, and `SystemZInfo`.

Dependencies/integration: pairs with MC target description and target info, not full codegen.

Risks: build-only metadata.

Study notes: confirms disassembler is an MC-layer library.

## `sources/llvm-project/llvm/lib/Target/SystemZ/Disassembler/SystemZDisassembler.cpp`
Purpose: decodes raw SystemZ instruction bytes into `MCInst`s, including registers, immediates, PC-relative operands, and symbolic branch targets.

Important symbols/configuration: `SystemZDisassembler` chooses instruction size from the top two bits of byte 0 and dispatches into generated decoder tables (`DecoderTable16/32/48`). Helper decoders map register-class indices via `SystemZMC::*Regs`, sign/zero-extend immediates, convert length fields, and resolve PC-relative doubleword-scaled branches via `tryAddingSymbolicOperand`.

Dependencies/integration: depends on generated disassembler tables, `MCDecoderOps`, target-register tables, and symbolic-disassembly callbacks from `MCDisassembler`. The operand decoder names must match generated table references.

Risks: SystemZ’s variable instruction lengths and scaled PC-relative fields make off-by-size/offset errors high impact. Some register decoders treat register 0 specially for address operands, so mismatched use of `IsAddr` would change semantics. Decoder coverage is only as good as the generated tables plus these helpers.

Study notes: the key architectural point is the 2/4/6-byte instruction-size split based on opcode prefix bits. The rest is mostly typed field decoding.

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/CMakeLists.txt`
Purpose: build rule for SystemZ MC target-description support.

Important symbols/configuration: builds `LLVMSystemZDesc` from object writers, asm printers/streamers, asm backend, code emitter, and target descriptor sources; links `CodeGenTypes`, `MC`, `Support`, and `SystemZInfo`.

Dependencies/integration: this is the MC-side descriptor library consumed by parser/disassembler/emitter paths.

Risks: build-only metadata.

Study notes: shows object writing, printing, encoding, and streamer support all live under `MCTargetDesc`.

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZELFObjectWriter.cpp`
Purpose: maps SystemZ fixups and target specifiers to ELF relocation types.

Important symbols/configuration: `SystemZELFObjectWriter` is 64-bit, ELF `EM_S390`, with addends. `getAbsoluteReloc` and `getPCRelReloc` map `FK_Data_*` and `SystemZ::FK_390_*` fixups to `R_390_*` relocations. `getRelocType` also interprets target specifiers like `S_NTPOFF`, `S_TLSGD`, `S_TLSLDM`, `S_GOT`, `S_PLT`, marks TLS symbols as `STT_TLS`, and selects specialized relocations like `R_390_TLS_GDCALL` or `R_390_GOTENT`. `needsRelocateWithSymbol` forces symbol-based relocation for `@GOT` and `@PLT`.

Dependencies/integration: depends on `SystemZMCFixups.h`, `SystemZMCTargetDesc.h`, ELF definitions, and MC fixup/specifier machinery. This is the ABI-critical mapping between assembler expressions and linker relocations.

Risks: relocation selection is highly format-sensitive; wrong fixup/specifier combinations call `reportError`. Several paths intentionally support only narrow forms, e.g. PC-relative GOT access or TLS call relocations, so missing cases would fail assembly rather than degrade.

Study notes: this is the definitive relocation semantics file for SystemZ ELF in the provided subset.

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.cpp`
Purpose: prints `MCInst`s in GNU SystemZ assembly syntax.

Important symbols/configuration: includes generated GNU asm writer; `printFormattedRegName` prefixes `%`; `printInst` delegates to generated `printInstruction` and then appends annotations.

Dependencies/integration: depends on `SystemZGNUInstPrinter.h` and generated writer tables. Used by asm printing/disassembly output paths.

Risks: behavior is mostly generated; handwritten part is syntax framing only.

Study notes: minimal wrapper around generated instruction formatting.

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.h`
Purpose: declares the GNU-syntax SystemZ MC instruction printer.

Important symbols/configuration: derives from `SystemZInstPrinterCommon`, exposes generated `getMnemonic`, `printInstruction`, `getRegisterName`, and overrides `printInst`. `printFormattedRegName` is private and customizes `%reg` rendering.

Dependencies/integration: used by MC layer consumers needing GNU syntax output.

Risks: header is straightforward; actual formatting logic is mostly generated or inherited.

Study notes: useful mainly to see the split between common printer logic and GNU-specific presentation.

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGOFFObjectWriter.cpp`
Purpose: maps SystemZ MC fixups/specifiers to GOFF relocation types.

Important symbols/configuration: `SystemZGOFFObjectWriter::getRelocType` maps `S_RCon`, `S_VCon`, `S_QCon`, and default PC-relative/absolute `S_None` to GOFF relocation constants such as `Reloc_Type_RCon`, `Reloc_Type_RICon`, and `Reloc_Type_ACon`.

Dependencies/integration: depends on `SystemZMCTargetDesc.h`, `SystemZMCAsmInfo.h`, and GOFF object-writer support. This is the GOFF analogue of the ELF relocation mapper, but much smaller.

Risks: unsupported modifiers hit `llvm_unreachable`, so specifier coverage must match all GOFF-emitting assembler/code-emitter paths.

Study notes: compact but ABI-relevant; it shows GOFF relocation modeling is specifier-driven rather than fixup-kind-rich.
