## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCAsmInfo.cpp`
Purpose: initializes MSP430 MC assembly/ELF properties. Key settings are `CodePointerSize = 4` for DWARF despite 16-bit code pointers, `CalleeSaveStackSlotSize = 2`, `CommentString = ";"`, `SeparatorString = "{"`, ELF BSS/directive flags, and `ExceptionsType = DwarfCFI`; this feeds asm/object/debug emission, with the main risk being debug/unwind assumptions diverging from the physical pointer size.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCAsmInfo.h`
Declares the MSP430-specific `MCAsmInfoELF` subclass and its ctor/`anchor()`. Its integration role is small but foundational: the MC layer instantiates this through target-registration code, so any new asm syntax or section policy starts here.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCCodeEmitter.cpp`
Purpose: converts `MCInst` to little-endian instruction words and records relocation fixups. Important symbols are `Offset` (mutable per-instruction extra-word tracker), `addFixup`, operand encoders like `getMemOpValue`/`getPCRelImmOpValue`/`getCGImmOpValue`, and the TableGen-generated `getBinaryCodeForInstr`; correctness depends on instruction size metadata, operand ordering, and fixup-kind selection staying aligned with TableGen encodings.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCTargetDesc.cpp`
This wires up all MC-side factories: asm info, instr/register/subtarget info, inst printer, code emitter, asm backend, and object streamer. It also seeds initial DWARF CFI state for CFA and return address using hardcoded 2-byte stack growth, so study this alongside frame lowering if unwind/debug behavior needs validation.

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCTargetDesc.h`
Public MC target-description header: declares factory entry points and pulls in generated register/instruction/subtarget enums. Integration role is “front door” glue between generic LLVM MC code and MSP430-specific implementations; generated `.inc` contracts are the main dependency surface.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430.h`
Top-level backend interface header. It exposes MSP430 condition-code enums plus pass factory/initializer declarations, and the numeric mapping of `MSP430CC::CondCodes` is ABI-like inside the backend because lowering, branch analysis, printing, and encoding all depend on it matching.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430.td`
Top-level TableGen target description. It defines subtarget features (`FeatureX`, hardware-multiplier modes), processors (`generic`, `msp430`, `msp430x`), includes the register/calling-convention/instruction descriptions, and declares assembler writer/parser hooks; this is the root schema from which many generated `*.inc` files used elsewhere are derived.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430AsmPrinter.cpp`
Purpose: prints MSP430 asm syntax and lowers `MachineInstr` to `MCInst` for streaming. Important behavior includes special handling of global-address prefixes to avoid assembler miscompiles, `printSrcMemOperand` rules for `SR`/`PC`-relative syntax, predicate verification before emission, and `EmitInterruptVectorSection` for `interrupt`-annotated functions; the high-risk area is target-specific syntax correctness around globals and ISR section emission.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430BranchSelector.cpp`
Late machine pass that expands out-of-range short branches into longer sequences and may split blocks when a `JCC` is not last. It depends on `getInstSizeInBytes`, block renumbering, and `reverseBranchCondition`; study notes: the algorithm is iterative and offset-sensitive, and its assumptions about layout successors and 10-bit word-relative ranges are central to correctness.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430CallingConv.td`
Declarative ABI fragment for simple return/argument rules: `i8`/`i16` returns in `R12..R15`, byval passed by value with 2-byte alignment, `i8` args promoted to `i16`, and scalar `i16` args stacked in 2-byte slots. Wider and special-case ABI behavior is not here; it is completed by custom C++ in lowering.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.cpp`
Core stack-frame implementation: decides FP usage, emits prologues/epilogues, builds DWARF CFI, spills/restores callee-saved regs, lowers call-frame pseudos, and creates a fixed FP slot before frame finalization. Dependencies are `MSP430MachineFunctionInfo`, `MSP430InstrInfo`, `MSP430RegisterInfo`, and DWARF CFI builders; the risk profile is high because many paths encode 2-byte stack assumptions and manually synchronize machine instructions with unwind state.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430FrameLowering.h`
Declares the frame-lowering hooks and helper methods such as `BuildCFI` and `emitCalleeSavedFrameMoves`. It is the contract consumed by subtarget/register-info code, and its exposed `STI`/`TII`/`TRI` references show how tightly frame lowering is coupled to the rest of the backend.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelDAGToDAG.cpp`
Custom DAG-to-DAG instruction selector with notable address-mode matching, inline-asm memory selection, frame-index lowering to `ADDframe`, and post-increment load/arithmetic fusion (`MOV*rp`, `ADD*rp`, etc.). Integration role is turning legalized DAG nodes into MSP430-specific machine nodes before scheduling; main risks are address-matcher backtracking subtleties and keeping custom cases consistent with TableGen patterns and pointer width conventions.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.cpp`
Central lowering file: configures operation legality, custom-lowers symbols/branches/selects/shifts/frameaddr/returnaddr/varargs/jump tables, implements calling-convention analysis, and expands custom inserter pseudos for shifts and selects by building CFG diamonds/loops. Important symbols include `AnalyzeArguments`, `LowerCCCArguments`, `LowerCCCCallTo`, `EmitCMP`, `LowerSETCC`, and `EmitShiftInstr`; study this first for ABI and IR-to-machine behavior, because many nontrivial MSP430 semantics live here rather than in TableGen.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.h`
Interface for the target-lowering implementation. It exposes the full set of custom lowering hooks, inline-asm constraint handling, “free truncate/zext” queries, and custom inserter entry points, which makes it a good roadmap for which IR operations MSP430 handles specially.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrFormats.td`
Defines the binary instruction-format classes and addressing-mode encodings used by the ISA description: double-operand, single-operand, conditional-jump, and pseudo forms. This is effectively the bitfield schema for MSP430 instructions, so encoder/decoder/printer correctness all depend on these layouts staying synchronized with code-emitter logic.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.cpp`
Runtime instruction-info helpers: emits stack-slot loads/stores, register copies, branch analysis/insertion/removal, condition reversal, and byte-size queries. It integrates with frame lowering, branch selection, and generic CodeGen passes; branch analysis is intentionally simple and only handles direct MSP430 branch forms.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.h`
Declares the `MSP430InstrInfo` wrapper around generated instruction metadata and exposes helper overrides plus `getFramePoppedByCallee`. It is the main imperative companion to `MSP430InstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.td`
The main ISA/selection specification. It defines custom SD nodes, asm operands, complex patterns, pseudos, branches/calls/moves/arithmetic/single-operand instructions, aliases, load/store patterns, wrapper/call lowering patterns, and several peepholes; this file is the highest-value study target because it explains both encoding families and selector intent in one place, with the main risk being hidden semantic assumptions in defs/uses/constraints.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.cpp`
Purpose: lower `MachineInstr` operands to `MCOperand`/`MCExpr` forms for asm/object emission. It handles globals, externals, jump tables, constant pools, block addresses, ignores implicit regs and reg masks, and currently supports only target flag `0`, so any future relocation flavors must extend these switch sites.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MCInstLower.h`
Declaration-only header for the machine-to-MC lowerer and symbol helper methods. Integration role is narrow but critical: asm printing routes through this class before the MC streamer sees instructions.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MachineFunctionInfo.cpp`
Tiny implementation file providing the vtable anchor and clone hook for MSP430 per-function state. Its importance is not local logic but preserving backend-specific function metadata during machine-function cloning.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MachineFunctionInfo.h`
Stores MSP430-specific per-function state: callee-saved frame size, return-address frame index, varargs frame index, and the synthetic sret return register. This state is shared by frame lowering and call/return lowering, so ABI/frame bugs often trace back to how these fields are initialized and consumed.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.cpp`
Implements callee-saved sets, reserved regs, frame-index elimination, and frame-register choice. Important details are different save sets for FP vs non-FP and interrupt vs normal functions, plus explicit offset rewriting relative to `SP` or `R4`; the riskiest logic is `eliminateFrameIndex`, which hardcodes saved-PC/FP layout assumptions and expands `ADDframe` into real instructions.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.h`
Declares the register-info overrides used by register allocation and frame elimination. It is a thin interface layer over generated register metadata plus the custom stack/frame logic.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.td`
Declarative register model: byte/word register pairs, subregister index, alt names (`pc`, `sp`, `sr`, `cg`, `fp`), DWARF numbers, and the `GR8`/`GR16` register classes. Integration role is broad across RA, asm parsing/printing, debug info, and TableGen-generated enums; study note: special registers are present in allocable classes but later reserved imperatively.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430SelectionDAGInfo.cpp`
Minimal constructor/destructor wrapper around generated SD-node metadata (`MSP430GenSDNodeInfo`). No custom algorithm lives here; its role is to expose target DAG node descriptions to the subtarget.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430SelectionDAGInfo.h`
Header for the target DAG-info wrapper and generated SD-node enum inclusion. It mainly exists so subtarget code can vend target-specific `SelectionDAGTargetInfo`.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.cpp`
Implements CPU/feature initialization and libcall lowering policy for hardware-multiplier modes. Key points are `initializeSubtargetDependencies`, hidden `-mhwmult` override semantics, construction of `InstrInfo`/`TLInfo`/`FrameLowering`/`TSInfo`, and mapping multiply libcalls to `__mspabi_*` implementations; the main study angle is how features influence runtime library choice more than instruction selection here.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.h`
Defines immutable per-target-machine MSP430 state and getters for instruction info, register info, frame lowering, target lowering, and DAG info. Risk: this backend owns a single `Subtarget` instance in `TargetMachine`, so there is no visible per-function subtarget specialization in this subset.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430TargetMachine.cpp`
Top-level target-machine implementation and pass pipeline. It registers the target, initializes asm-printer/isel passes, creates `MSP430MachineFunctionInfo`, defaults relocation/code model choices, and schedules atomic expansion, DAG isel, and pre-emit branch selection; integration-wise this is the backend entry point that ties IR/codegen/MC layers together.

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430TargetMachine.h`
Declares `MSP430TargetMachine`, its single owned `Subtarget`, ELF object-file lowering, pass-config creation, and machine-function-info factory. It is the high-level container for the backend’s long-lived state.

## `sources/llvm-project/llvm/lib/Target/MSP430/TargetInfo/CMakeLists.txt`
Build wiring for the minimal target-info component `LLVMMSP430Info`. It compiles `MSP430TargetInfo.cpp`, links `MC` and `Support`, and contributes to the `MSP430` LLVM component; this is the smallest build slice needed for target registration/discovery.

## `sources/llvm-project/llvm/lib/Target/MSP430/TargetInfo/MSP430TargetInfo.cpp`
Implements the global `Target` singleton accessor and registers the `Triple::msp430` target name/description. Its integration role is earliest target discovery; without this, the rest of the backend is unreachable by target lookup.

## `sources/llvm-project/llvm/lib/Target/MSP430/TargetInfo/MSP430TargetInfo.h`
Small declaration header exposing `getTheMSP430Target()`. It is intentionally minimal so other backend layers can refer to the registered target without pulling larger dependencies.

## `sources/llvm-project/llvm/lib/Target/Mips/AsmParser/CMakeLists.txt`
Unrelated to MSP430 logic, this build file defines `LLVMMipsAsmParser` from `MipsAsmParser.cpp` and links `MC`, `MCParser`, `MipsDesc`, `MipsInfo`, `Support`, and `TargetParser`. Study note: it is useful only as a comparison point for LLVM component-library CMake structure, not for MSP430 backend behavior.
