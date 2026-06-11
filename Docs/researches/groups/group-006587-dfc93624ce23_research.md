## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.cpp`
- Purpose: main SPARC `SelectionDAG` lowering implementation. It handles calling conventions, returns, formal args, call lowering, TLS/global address formation, varargs, `f128` soft/hard-quad handling, atomic lowering policy, inline-asm constraints, DAG combines, and custom pseudo expansion.
- Important symbols/configuration: `CC_Sparc_*` and `Analyze_CC_Sparc64_*` encode ABI register/stack assignment; `toCallerWindow()` maps callee `%i*` to caller `%o*`; `LowerFormalArguments_*`, `LowerCall_*`, and `LowerReturn_*` are the core ABI paths; `fixupVariableFloatArgs()` rewrites 64-bit varargs FP passing; `LowerGlobalTLSAddress()` emits TLS model-specific sequences; the constructor programs legalization via many `setOperationAction()` calls keyed by subtarget features like `is64Bit()`, `isV9()`, `isVIS3()`, `hasHardQuad()`, `usePopc()`, and `useSoftFloat()`.
- Dependencies: generated calling-conv logic from `SparcGenCallingConv.inc`; `SparcMachineFunctionInfo` for sret/varargs/global-base state; `SparcRegisterInfo`/`SparcSubtarget`; ELF relocation enums; generic LLVM DAG, calling-conv, and MachineFunction APIs.
- Integration role: this is the bridge from LLVM IR/legalized DAG nodes into SPARC-specific DAG nodes (`SPISD::*`) and ABI-correct physreg/stack usage. Its custom nodes and calling-conv choices are later matched by TableGen patterns and machine instruction lowering.
- Risks: ABI logic is full of hard-coded offsets and slots (`64`, `68`, `92`, `96`, `128`, stack bias), so 32/64-bit or endianness mistakes are easy to introduce. Several paths pack/unpack split values manually (`v2i32`, `f64`, `f128`, paired `i32` in high/low 64-bit halves), and varargs behavior differs between fixed and variadic FP arguments. Tail calls are deliberately conservative, and calls are diagnosed as unsupported when argument registers are reserved.
- Study notes: read this alongside `SparcInstr64Bit.td` for `SPselect*`, branch, and address patterns. The `f128` paths are especially important: some are instruction-based, others become ABI libcalls with explicit hidden-pointer handling.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelLowering.h`
- Purpose: declaration surface for SPARC target lowering.
- Important symbols/configuration: `SparcTargetLowering` overrides nearly all relevant lowering hooks: operation lowering, call/return/formal-arg lowering, DAG combines, asm constraints, fence insertion, atomic expansion policy, custom inserter expansion, and post-isel instruction adjustment. It also exposes SPARC-specific helpers like `makeAddress()`, `LowerF128Op()`, `LowerF128Compare()`, and `IsEligibleForTailCallOptimization()`.
- Dependencies: `Sparc.h`, `TargetLowering`, generated target types, and `SparcSubtarget`.
- Integration role: this header is the API map for the large `.cpp` implementation and shows which behaviors are target-customized versus inherited from `TargetLowering`.
- Risks: most special cases are only visible in the `.cpp`; the header alone does not reveal which hooks are ABI-critical versus performance-only. Methods like `ReplaceNodeResults`, `emitLeadingFence`, and `emitTrailingFence` are easy to overlook when tracing atomic or legalization behavior.
- Study notes: use this as the index when navigating lowering behavior; it cleanly separates 32-bit and 64-bit call/arg/return entry points.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstr64Bit.td`
- Purpose: 64-bit SPARC v9 instruction definitions and SelectionDAG patterns.
- Important symbols/configuration: patterns for free `anyext`/`trunc`, `zext`/`sext` via `SRLri`/`SRAri`, 64-bit shifts `SLLX/SRLX/SRAX`, large-immediate materialization helpers (`HIX22`, `LOX10`, `HH22`, `HM10`), 64-bit ALU and compare patterns, `LDX/LDSW/STX`, `BPXCC`, `MOVXCC`, `MOVR`, FP register-conditional moves, `FXTO*`/`F*TOX`, 64-bit atomics (`CASXA`), `TXCC`, and `SPhi`/`SPlo` address/TLS patterns.
- Dependencies: predicates such as `Is64Bit`, `HasV9`, `HasVIS3`, `HasHardQuad`; encoding classes from `SparcInstrFormats.td`; custom SDNodes produced by lowering like `SPcmpicc`, `SPselectxcc`, `SPselectreg`, `tlsadd`, `SPhi`, and `SPlo`.
- Integration role: this file is the pattern side of the lowering contract. Many custom DAG nodes emitted in `SparcISelLowering.cpp` are expected to land here.
- Risks: immediate materialization is subtle and architecture-specific; the file documents multi-instruction worst cases for 64-bit constants. The comment `FIXME` on simm13-as-`i32` shows a known type-model mismatch. Condition-code selection is split between `%icc`, `%xcc`, and register-condition branches, so mismatched node types can select the wrong instruction family.
- Study notes: compare `LowerBR_CC`, `LowerSELECT_CC`, `makeAddress`, and `LowerGlobalTLSAddress` against the patterns here; those pairings explain most nontrivial 64-bit instruction selection.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrAliases.td`
- Purpose: assembler-facing aliases, synthetic instructions, and mnemonic compatibility mappings.
- Important symbols/configuration: alias multiclasses for integer/FP/register-condition branches and moves; synthetic aliases like `cmp`, `jmp`, `call`, `tst`, `ret`, `retl`, `restore`, `save`, `set`, `setsw`, `setx`, `inc/dec`, bit-test/set/clear/toggle, `clr`, `mov`, `cas/casx`, `signx`, and `pause`; many GNU/Solaris mnemonic aliases; `EmitPriority` controls printing preference.
- Dependencies: underlying instruction defs from the main SPARC `.td` files plus predicates such as `HasV9`, `Is64Bit`, `HasHardQuad`, and `HasOSA2011`.
- Integration role: mostly parser/printer surface rather than optimizer/codegen core, but it defines the textual ISA users see and the spellings accepted by inline asm / MC layers.
- Risks: alias density means round-tripping can be non-obvious, especially where `%ncc` is accepted as `%icc` or `%xcc` depending on mode. Some aliases intentionally do not print back (`EmitPriority = 0`), so source spelling and disassembly spelling may differ. There is also a visible comment typo around `save`/`restore`, which is harmless to codegen but confusing for readers.
- Study notes: this file is the quickest way to map `SPCC` condition encodings to human mnemonics and to understand why machine opcodes seen in MIR/disassembly may not match original assembly spelling.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrCrypto.td`
- Purpose: definitions for SPARC cryptographic extension instructions.
- Important symbols/configuration: helpers `FourOpImm` and `FourOp`; AES round/key-expansion ops, Camellia ops, `CRC32C`, DES ops, stateful `MD5/SHA1/SHA256/SHA512`, and big-number ops `MPMUL/MONTMUL/MONTSQR`. All are gated by `HasCrypto`.
- Dependencies: base encoding classes like `F3_3`/`F3_4`, `DFPRegs`, integer regs, and subtarget predicate `HasCrypto`.
- Integration role: defines machine instructions and their architectural register effects. Most entries have empty selection patterns here, so they likely surface through inline asm or other target-specific lowering not shown in this prompt.
- Risks: several instructions declare large implicit `Uses`/`Defs` sets, especially hash and Montgomery operations, so register pressure and scheduling hazards are explicit parts of the model. The no-operand hash instructions encode architectural fixed-register state rather than SSA-style explicit dataflow.
- Study notes: treat this as ISA modeling, not DAG lowering. To understand how frontends access these ops, look for intrinsics or pattern glue elsewhere in the backend.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrFormats.td`
- Purpose: foundational TableGen instruction-format and encoding classes for SPARC.
- Important symbols/configuration: base `InstSP`; format families `F2`, `F3`, `F4`; specialized subclasses for branches, CAS/ASI forms, immediate/register shifts, FP unary/binary/compare encodings, 4-operand instructions, trap encodings, and `AsmPseudoInst`. Bit assignments for `op`, `op2`, `op3`, `opf`, condition fields, annul/predict bits, and operand slots are defined here.
- Dependencies: LLVM TableGen `Instruction` base class and itinerary types; nearly every SPARC `.td` instruction file instantiates these classes.
- Integration role: this is the encoding backbone of the backend. Later instruction definitions rely on it for both binary layout and pattern plumbing.
- Risks: any bug here is systemic because many instructions share the same classes. Special cases like `F3_1_cas_asi` and the different branch encodings show where SPARC’s ISA diverges from simpler regular forms.
- Study notes: when a specific instruction definition is hard to parse, come back here first; it explains which bits belong to opcode, condition, prediction, immediate, ASI, or sub-op fields.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.cpp`
- Purpose: machine-level instruction-info implementation for SPARC after instruction selection.
- Important symbols/configuration: stack-slot recognizers `isLoadFromStackSlot` / `isStoreToStackSlot`; branch helpers (`analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `isBranchOffsetInRange`); `copyPhysReg` for integer/FP/ASR copies including subregister decomposition; stack spill/reload emitters; `getGlobalBaseReg()` using `GETPCX`; `getInstSizeInBytes()` with delay-slot-aware sizing; compare analysis/optimization; post-RA pseudo expansion for `LOAD_STACK_GUARD` and `V8BAR`.
- Dependencies: generated `SparcGenInstrInfo.inc`, `SparcMachineFunctionInfo`, `SparcSubtarget`, `SparcRegisterInfo`, branch opcodes and `SPCC` enums, MachineFunction/frame/memoperand infrastructure.
- Integration role: this file serves later codegen passes, register allocation, branch relaxation, spill code emission, pseudo expansion, and some peephole compare optimization.
- Risks: branch analysis only handles recognized SPARC terminator shapes; anything more complex falls back conservatively. Instruction sizing intentionally counts delay slots, which affects relaxation decisions. `optimizeCompareInstr()` is careful about live/use of `ICC`, but correctness depends on opcode coverage and exact branch/move condition forms.
- Study notes: pair this with `SparcInstrAliases.td` and `SparcInstrFormats.td` for branch families, and with `SparcISelLowering.cpp` for the `GETPCX`/global-base and stack-guard paths.

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.h`
- Purpose: declaration of the SPARC `TargetInstrInfo` implementation.
- Important symbols/configuration: `SPII` target flags, `SparcInstrInfo` state (`RI`, `Subtarget`), and overrides for stack-slot recognition, branch analysis/editing, physical copies, spill/reload emission, instruction sizing, compare optimization, global-base allocation, and post-RA pseudo expansion.
- Dependencies: `SparcRegisterInfo.h`, `TargetInstrInfo`, and generated `SparcGenInstrInfo.inc`.
- Integration role: API surface for machine-level SPARC behavior consumed by generic LLVM codegen passes.
- Risks: the header is compact, but many behaviors are target-critical and implemented entirely in the `.cpp`; readers can miss that compare optimization, stack-guard lowering, and branch offset validation all live here rather than in lowering.
- Study notes: use this file as the machine-pass counterpart to `SparcISelLowering.h`; together they separate DAG-level and MachineInstr-level responsibilities cleanly.
