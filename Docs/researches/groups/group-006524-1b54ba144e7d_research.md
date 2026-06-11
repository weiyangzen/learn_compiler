## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLSXInstrInfo.td`
Purpose: main TableGen description for LSX SIMD support: custom SelectionDAG node types, instruction classes, concrete opcodes, pseudo-ops, pattern matching, and intrinsic lowering.
Important symbols/configuration: `SDT_LoongArch*` profiles define legal DAG operand/result shapes; `loongarch_*` SDNodes model custom ISD ops; `LSX*` classes wrap encoding formats; `Predicates = [HasExtLSX]` gates most definitions; many `PatFrag`/`ComplexPattern` helpers encode splats, immediates, and shuffle/bitmask idioms.
Dependencies: relies on register classes like `LSX128`, scalar classes `GPR`/`CFR`, format classes such as `Fmt3R_VVV`, helper functions like `selectVSplatImm*`, `LoongArchTargetLowering::isFPImmVLDILegal`, and generated instruction records `LAInst`.
Integration role: this is the selector/assembler contract for LSX, bridging LLVM DAG ops, intrinsics, pseudo-instructions, and final encoded instructions including loads/stores, vector ALU, FP vector ops, comparisons, shuffles, insert/extract, and special broadcasts.
Risks: correctness is spread across many hand-written patterns; immediate-width mismatches or overlapping patterns could silently select the wrong instruction. Custom inserter pseudos (`VecCond`, `PseudoVMSK*`, `PseudoCTPOP*`) depend on backend C++ expansion not shown here.
Study notes: read in layers: SDNodes and patfrags first, then instruction template classes, then opcode blocks, then generic `Pat*` multiclasses, then intrinsic mappings. The file also reveals where LSX semantics are specialized versus reused from generic DAG nodes.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLVZInstrInfo.td`
Purpose: declares a small LVZ extension instruction set, apparently virtualization/control oriented.
Important symbols/configuration: `Predicates = [HasExtLVZ]`; `GCSRRD`, `GCSRWR`, `GCSRXCHG` are CSR-style ops with `uimm14` CSR numbers; `GTLBFLUSH` and `HVCL` are fixed encodings; whole block is marked `hasSideEffects = 1`.
Dependencies: uses generic format classes `FmtCSR`, `FmtCSRXCHG`, `FmtI32`, `MISC_I15`, and register classes `GPR`/`GPRNoR0R1`.
Integration role: enables parsing/encoding/selection exposure for LVZ control instructions while enforcing the architectural constraint that exchange ops cannot use `r0/r1` in `rj`.
Risks: because everything is side-effecting and non-memory, later passes must preserve ordering; the `GCSRXCHG` operand class restriction is ABI/encoding critical.
Study notes: this file is intentionally narrow; compare it with `LoongArchRegisterInfo.td` for why `GPRNoR0R1` exists.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMCInstLower.cpp`
Purpose: lowers `MachineInstr`/`MachineOperand` into MC-layer `MCInst`/`MCOperand` for assembly and object emission.
Important symbols/configuration: `lowerSymbolOperand` maps `LoongArchII` target flags to ELF relocation kinds or `LoongArchMCExpr` variants; `lowerLoongArchMachineOperandToMCOperand` handles register, immediate, CPI, GA, MBB, extern, block-address, JTI, and raw `MCSymbol`.
Dependencies: `AsmPrinter`, `MCContext`, `MCSymbolRefExpr`, `MCBinaryExpr`, `ELF` reloc constants, and `LoongArchII::{getDirectFlags,hasRelaxFlag}`.
Integration role: this is the last target-specific translation step before emission; it preserves relocation semantics and offset addends encoded on machine operands.
Risks: unknown target flags hit `llvm_unreachable`; missing a new `MO_*` flag here would break emission. Offset addition is skipped for JTI/MBB operands by design, so operand-type assumptions matter.
Study notes: the switch in `lowerSymbolOperand` is the relocation vocabulary for the backend; compare it with assembler fixup handling in `LoongArchAsmBackend.cpp`.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMachineFunctionInfo.h`
Purpose: stores LoongArch-specific per-`MachineFunction` state not represented in generic LLVM structures.
Important symbols/configuration: varargs bookkeeping (`VarArgsFrameIndex`, `VarArgsSaveSize`), callee-saved stack size, spill slot for branch relaxation, `SExt32Registers` cache, and `JumpInfos` for `annotate-tablejump`.
Dependencies: `MachineFunctionInfo`, `MachineInstr`, `Register`, `SmallVector`, `DenseMap`-based `clone`.
Integration role: shared scratchpad for frame lowering, W-instruction optimization (`isSExt32Register`), and jump-table annotation logic.
Risks: `SExt32Registers` is linear searched with `is_contained`; fine for small sets but easy to misuse as authoritative data if not populated consistently. Accessors for `JumpInfos` lack bounds checks.
Study notes: this file explains how later MI passes can know a live-in/copy is already sign-extended without recomputing it from IR every time.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchMergeBaseOffset.cpp`
Purpose: MI-level peephole pass that folds explicit address-offset arithmetic back into LoongArch global/TLS address materialization sequences, or into memory ops using those addresses.
Important symbols/configuration: two `detectFoldable` overloads cover PC-relative global/CPI/block-address sequences and TLS local-exec sequences; `detectAndFoldOffset`, `foldOffset`, `foldLargeOffset`, and `foldIntoMemoryOps` implement transformations; pass requires SSA and preserves CFG.
Dependencies: `MachineRegisterInfo` one-use analysis, `LoongArchII` target flags, `LoongArchInstrInfo`, target/subtarget code-model assumptions, inline asm operand flag parsing.
Integration role: runs pre-regalloc from `LoongArchTargetMachine.cpp`; shrinks address setup sequences, can rewrite loads/stores to indexed forms (`*X`) for large offsets, and strips relax flags when transformed sequences are no longer linker-relaxable.
Risks: one-use assumptions are strict and central; incorrect reuse detection would be unsafe. `foldIntoMemoryOps` rewrites inline asm memory operands and normal memory ops differently, which is fragile. Large-offset folding depends on reconstructing constants from instruction chains with exact opcode forms.
Study notes: read the comments before each detector; they are unusually precise and effectively define the accepted mini-IR patterns and safety conditions.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchOptWInstrs.cpp`
Purpose: optimizes LA64 `*W` / `*D` machine instructions by removing redundant sign-extensions and converting between W-suffixed and D-suffixed forms based on demanded high bits.
Important symbols/configuration: pass stats `NumRemovedSExtW`/`NumTransformedToWInstrs`; CLI switches `loongarch-disable-sextw-removal` and `loongarch-disable-cvt-to-d-suffix`; analysis helpers `hasAllNBitUsers`, `isSignExtendingOpW`, `isSignExtendedW`, and opcode map `getWOp`.
Dependencies: `LoongArchMachineFunctionInfo` for known sign-extended live-ins, `MachineRegisterInfo` use-def walks, subtarget feature `hasDiv32`, and target preference `preferWInst()`.
Integration role: added during machine SSA optimization on LoongArch64; canonicalizes arithmetic/load forms and removes `ADDI.W rd, rs, 0`-style sexts when provably redundant.
Risks: this pass is entirely dataflow/semantics-driven and conservative by opcode whitelist; a missed or misclassified opcode can cause either lost optimization or wrong-code. It only handles one-def instructions in the demand analysis.
Study notes: `hasAllNBitUsers` is the key mental model: it propagates “only low N bits matter” through a curated MI graph. The sign-extension reasoning also reaches back to call return attributes via preceding call/copy patterns.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.cpp`
Purpose: implements physical register policy, frame-index elimination, reserved registers, and stack realignment checks.
Important symbols/configuration: constructor sets `R1` as RA in generated base class; `getCalleeSavedRegs`/`getCallPreservedMask` dispatch on calling convention and ABI; `getReservedRegs` reserves `r0`, `tp`, `sp`, `r21`, optional `fp`/`bp`; `eliminateFrameIndex` rewrites FI operands and expands CFR pseudo spill/reload.
Dependencies: `LoongArchFrameLowering`, `LoongArchInstrInfo`, generated register info, `MachineInstrBuilder`, `TargetFrameLowering`, `StackOffset`.
Integration role: central register allocator/frame lowering hook; resolves stack references into legal base+offset forms and synthesizes scratch-register sequences when offsets are too large or misaligned for vector-element store encodings.
Risks: `eliminateFrameIndex` has many opcode-specific offset legality checks and special cases; adding new FI-consuming ops without updating this file is risky. The “temporary placeholder” comment suggests the implementation is intentionally minimal in some areas.
Study notes: the vector element store cases (`VSTELM_*`/`XVSTELM_*`) are a good example of target-specific immediate constraints leaking into frame-index elimination.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.h`
Purpose: public declaration of `LoongArchRegisterInfo`, exposing target register hooks to the rest of codegen.
Important symbols/configuration: overrides for callee-saved masks, reserved regs, pointer register class, frame-index elimination, frame register, scavenging requirements, and stack realignment.
Dependencies: generated `LoongArchGenRegisterInfo.inc` and LLVM `TargetRegisterInfo`.
Integration role: thin interface layer used by instruction info, frame lowering, and register allocation.
Risks: mostly declarative; behavioral risk lives in the `.cpp`, but the always-true scavenging hooks are an important contract for later passes.
Study notes: this header is short because nearly all target policy is either generated or implemented in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.td`
Purpose: canonical TableGen description of LoongArch register files, register classes, subregister relationships, DWARF mappings, and allocator ordering.
Important symbols/configuration: base classes `LoongArchReg*`; subreg indices `sub_32`, `sub_64`, `sub_128`; GPRs `R0..R31` with ABI alias names; `GRLenVT`/`GRLenRI` switch width by hardware mode; register classes `GPR`, `GPRT`, `GPRJR`, `GPRNoR0R1`, `FPR32`, `FPR64`, `CFR`, `FCSR`, `LSX128`, `LASX256`, `SCR`.
Dependencies: generated consumers in register info, instruction defs, asm printer/parser, DWARF info, and vector instruction files.
Integration role: this file defines the structural register model the rest of the backend uses, including aliasing between FP and vector registers (`VR#` aliased to `F#_64`, `XR#` to `VR#`).
Risks: register-class ordering affects allocation heuristics; aliasing/subregister choices affect copy/extract/insert legality and debug info. Special classes like `GPRNoR0R1` encode semantic hazards for specific instructions.
Study notes: pay attention to class intent comments; several later files directly depend on these specialized subsets, especially CSR exchange and indirect-jump restrictions.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.cpp`
Purpose: instantiates target SelectionDAG node metadata using generated `LoongArchGenSDNodeInfo`.
Important symbols/configuration: `GET_SDNODE_DESC` include and constructor wiring into `SelectionDAGGenTargetInfo`.
Dependencies: generated SDNode info from TableGen.
Integration role: provides the target-specific `SelectionDAGTargetInfo` object later attached by the subtarget.
Risks: minimal hand-written logic; behavior depends almost entirely on generated data.
Study notes: this file is small because the interesting DAG node definitions live in `.td` sources such as `LoongArchLSXInstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSelectionDAGInfo.h`
Purpose: declaration of the LoongArch `SelectionDAGTargetInfo` wrapper.
Important symbols/configuration: exposes generated SDNode enum include and a trivial subclass `LoongArchSelectionDAGInfo`.
Dependencies: LLVM `SelectionDAGTargetInfo` and generated `LoongArchGenSDNodeInfo.inc`.
Integration role: lets `LoongArchSubtarget` own and return target DAG metadata through a stable interface.
Risks: none beyond generated-data consistency.
Study notes: useful mainly as the type anchor connecting subtarget setup to generated DAG metadata.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.cpp`
Purpose: initializes per-subtarget feature state, ABI choice, processor defaults, and SelectionDAG support objects.
Important symbols/configuration: hidden CLI `loongarch-use-aa`; `initializeSubtargetDependencies` chooses default CPUs (`generic-la32`/`generic-la64`), parses features, validates LA32/LA64 consistency against triple, sets `GRLen`/`GRLenVT`, and computes ABI; `initializeProperties` sets default function/loop alignment and max alignment bytes.
Dependencies: generated subtarget info, `LoongArchABI::computeTargetABI`, `LoongArchFrameLowering`, `LoongArchTargetLowering`, `LoongArchSelectionDAGInfo`.
Integration role: this is the construction-time hub for backend configuration, feeding later instruction selection, frame lowering, TTI, and pass heuristics.
Risks: triple/feature mismatches are fatal. Alignment defaults are hard-coded to LA464-inspired values, so performance tuning for other cores is intentionally deferred.
Study notes: the subtarget owns several target-policy defaults that are not in TableGen yet, especially alignment and alias-analysis enablement.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchSubtarget.h`
Purpose: declares the LoongArch subtarget object and exposes target feature/state queries to the backend.
Important symbols/configuration: stores generated feature booleans, `GRLen`, `GRLenVT`, ABI, frame lowering, instr info, target lowering, DAG info, alignment knobs, and `MaxInterleaveFactor`.
Dependencies: frame lowering, ISel lowering, instr/register info, base info, target machine.
Integration role: the main shared configuration object returned per function by the target machine; nearly every backend component queries it for feature predicates and policy.
Risks: `is64Bit()` is defined as `HasLA64`, so feature consistency established in the `.cpp` is essential. Some defaults are explicitly provisional.
Study notes: read this with `LoongArchGenSubtargetInfo.inc` in mind; many feature getters are generated, while target-specific policy getters are hand-written here.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.cpp`
Purpose: registers the LoongArch target, defines target-machine construction defaults, caches per-function subtargets, and configures the pass pipeline.
Important symbols/configuration: hidden toggles for dead-def elimination, loop prefetch, merge-base-offset, sink-fold; code model helper permits only small/medium on all targets and large only on LA64; `LoongArchPassConfig` inserts target-specific passes at IR, machine SSA, pre-regalloc, and pre-emit stages.
Dependencies: `LoongArchMachineFunctionInfo`, TTI, target info registration, atomic expand, branch relaxation, pseudo expansion, DAG ISel.
Integration role: this file is the backend orchestration layer: it creates subtargets, machine-function info, and the ordered pass sequence including `LoongArchOptWInstrsPass` and `LoongArchMergeBaseOffsetOptPass`.
Risks: subtarget cache key is `CPU + TuneCPU + FS`, so ABI comes from module/options rather than the key. Pass ordering matters a lot; moving merge/expand/W-opt passes would change legality assumptions.
Study notes: use this file to locate where each optimization or pseudo-expansion pass runs relative to regalloc and emission.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.h`
Purpose: declaration of `LoongArchTargetMachine`, including subtarget lookup, object-file lowering, machine-function info creation, and pass config hooks.
Important symbols/configuration: owns `TLOF` and a mutable `SubtargetMap`; declares `isNoopAddrSpaceCast` as always true.
Dependencies: `LoongArchSubtarget`, `CodeGenTargetMachineImpl`, LLVM pass infrastructure.
Integration role: public entry point for the backend used by LLVM target registration and later codegen clients.
Risks: the always-noop addrspace cast claim is a strong semantic contract.
Study notes: most behavior is in the `.cpp`; this header mainly defines ownership boundaries.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.cpp`
Purpose: provides LoongArch-specific TTI answers for register widths/counts, popcount support, prefetching, reduction handling, and `memcmp` expansion.
Important symbols/configuration: vector register width is 256 with LASX, 128 with LSX, else default; register counts are hard-coded (`GPRRC` = 30 allocatable scalar regs, `FPRRC`/`VRRC` contingent on features); `getPopcntSupport` is fast only with LSX; `enableMemCmpExpansion` is gated by `hasUAL()`.
Dependencies: `LoongArchSubtarget`, `LoongArchTargetLowering`, LLVM `TTI`.
Integration role: feeds mid-end and late scalar/vector heuristics with target-aware capabilities and preferences.
Risks: register-count and width answers are heuristic-facing and can materially affect vectorization/unrolling/interleaving. `shouldExpandReduction` suppresses expansion only for a specific intrinsic subset.
Study notes: this is where LSX/LASX begin to influence optimizer cost models, not just instruction selection.

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.h`
Purpose: declares `LoongArchTTIImpl`, the target-specific `BasicTTIImplBase` subclass.
Important symbols/configuration: internal enum of register classes (`GPRRC`, `FPRRC`, `VRRC`); stores `ST` and `TLI`; overrides key TTI hooks and explicitly returns invalid cost for `getPartialReductionCost`.
Dependencies: `LoongArchSubtarget`, `LoongArchTargetMachine`, LLVM analysis/cost-model infrastructure.
Integration role: adapter between generic optimizer queries and LoongArch-specific cost/capability answers.
Risks: returning invalid partial-reduction cost delegates behavior to callers/defaults; that can affect vector reduction planning.
Study notes: read together with the `.cpp`; the header shows exactly which TTI hooks the backend chose to specialize.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/CMakeLists.txt`
Purpose: declares the `LLVMLoongArchDesc` MC/target-description component build.
Important symbols/configuration: builds asm backend, base info, ELF writer/streamer, printer, MC asm/code emitter, target desc, immediate materialization, and target streamer sources; links `MC`, `LoongArchInfo`, `Support`, `TargetParser`.
Dependencies: LLVM component build system and the listed source units.
Integration role: packages the MC-layer implementation used by assembler/disassembler/object emission and target registration.
Risks: build manifest only; omissions here would cause missing symbols/features at link time.
Study notes: this file is the quick inventory of the MC-side implementation surface.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.cpp`
Purpose: implements the MC assembler backend: fixup kind lookup, fixup encoding, relocation emission, linker-relaxation handling, DWARF relaxation, and nop emission.
Important symbols/configuration: `getFixupKind` maps textual reloc names to ELF fixup kinds; `getFixupKindInfo` defines target fixup bit layouts; `adjustFixupValue` encodes branches and hi/lo pieces; `addReloc` handles ordinary relocations, relax relocations, and add/sub relocation pairs; `relaxAlign`, `relaxLEB128`, `relaxDwarfLineAddr`, and `relaxDwarfCFA` synthesize relocatable debug/alignment fragments.
Dependencies: ELF relocation constants, `LoongArchFixupKinds.h`, `MCAssembler`/`MCObjectWriter`, section/linker-relaxation state, DWARF opcodes, endian helpers.
Integration role: this is the object-emission authority for how LoongArch fixups become bytes and relocations, especially when linker relaxation or symbolic differences are involved.
Risks: relocation/fixup logic is subtle and high impact. PC-relative resolution and linker-relaxable section handling are complex; mistakes here become object-format or linker bugs, not just codegen misselection. `writeNopData` assumes 4-byte nop granularity.
Study notes: compare `lowerSymbolOperand` in `LoongArchMCInstLower.cpp` with `addReloc` here to understand the full machine-operand-to-relocation path.

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.h`
Purpose: declares the LoongArch MC assembler backend and its relaxation/relocation helpers.
Important symbols/configuration: stores `STI`, `OSABI`, `Is64Bit`, target options, section-to-align-marker map, and a temporary symbol used for PC-relative resolution checks.
Dependencies: MC backend interfaces, LoongArch base/fixup/MC target headers.
Integration role: defines the backend API surface consumed by the MC layer and object writer creation path.
Risks: stateful helpers like `SecToAlignSym` and `PCRelTemp` are essential to correct relaxation behavior; misuse would affect emitted relocations.
Study notes: the header makes it clear that alignment relaxation and relocation insertion are first-class responsibilities of this backend, not separate passes.
