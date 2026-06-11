## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.cpp`

Implements VE’s `TargetInstrInfo` behavior that cannot be expressed in TableGen alone: branch analysis/editing, physical register copies, stack-slot spill/reload helpers, immediate folding, global-base setup, and post-RA pseudo expansion.

- Important symbols:
  - `IsIntegerCC`, `GetOppositeBranchCondition`: classify/invert `VECC::CondCode`; branch reversal depends on the enum layout staying coherent with TableGen condition codes.
  - `isUncondBranchOpcode`, `isCondBranchOpcode`, `isIndirectBranchOpcode`, `parseCondBranch`: recognize VE branch opcode families and normalize `Cond` as `{cc, lhs, rhs}`.
  - `analyzeBranch` / `insertBranch` / `removeBranch` / `reverseBranchCondition`: CFG-facing hooks used by LLVM passes for terminator reasoning and rewriting.
  - `copyPhysReg`, `copyPhysSubRegs`, `IsAliasOfSX`: select copy sequences by register class, including scalar, vector mask, VM512, and `F128`.
  - `isLoadFromStackSlot` / `isStoreToStackSlot` and `storeRegToStackSlot` / `loadRegFromStackSlot`: recognize and materialize direct frame-index accesses, including pseudo ops like `LDQrii`, `LDVMrii`, `LDVM512rii`.
  - `foldImmediate`: peephole-folds `ORim` / `LEAzii` immediates into rr-users by switching to `ri`, `ir`, or `rm` forms for a hardcoded opcode set.
  - `getGlobalBaseReg`: reserves `%s15`/`SX15` as GOT base and inserts `GETGOT` in the entry block via `VEMachineFunctionInfo`.
  - `expandPostRAPseudo`: lowers pseudos after register allocation, notably stack growth probes, VM512 logical ops, `LVMy*`/`SVMyi`, and pseudo `VFMK`.
  - `expandExtendStackPseudo`, `expandGetStackTopPseudo`: custom ABI/runtime lowering around stack-limit probing and VE stack-top calculation.

- Dependencies and configuration:
  - Pulls in `VEInstrInfo.h`, `VE.h`, `VEMachineFunctionInfo.h`, `VESubtarget.h`, plus core CodeGen classes like `MachineBasicBlock`, `MachineFrameInfo`, `MachineInstrBuilder`, `MachineMemOperand`, `MachineRegisterInfo`.
  - Uses generated instruction metadata from `VEGenInstrInfo.inc`.
  - Depends on VE register classes/opcodes/condition enums defined elsewhere, especially `VE::...`, `VECC::...`, and register class membership checks.

- Integration role:
  - This is the imperative backend glue between TableGen-defined instruction forms and LLVM generic passes.
  - Branch hooks support block layout, tail duplication, and CFG cleanup.
  - Stack-slot helpers drive register allocator spill/reload generation.
  - Pseudo expansion bridges target-independent IR/MIR pseudos into concrete VE machine instructions once register allocation and frame information are known.

- Risks / edge cases visible here:
  - Branch recognition is intentionally narrow: assertions reject some branch families (“word/double/float always” indirect/unconditional forms) because the lowering expects only long variants.
  - `insertBranch` assumes condition vectors have exactly 0 or 3 operands and only partially validates operand kinds.
  - `copyPhysReg` hardcodes `SX16` as a temporary for vector copies; comment notes register scavenging would be better.
  - `foldImmediate` is a hand-maintained whitelist; unsupported opcodes or i32 paths remain unfused, and correctness depends on exact operand positions/commutability assumptions.
  - `expandExtendStackPseudo` mutates CFG and emits a monitor call sequence with fixed architectural registers (`SX61`-`SX63`, `%sp`, `%sl`, `%tp` aliases); ABI changes would require synchronized updates.
  - VM512 expansion assumes the upper/lower physical register mapping formula in `getVM512Upper/Lower`.

- Study notes:
  - Read this with the branch multiclasses in `VEInstrInfo.td`; the C++ opcode-family checks mirror those generated names.
  - The post-RA pseudo expansion paths are where VE-specific ABI/runtime behavior becomes concrete; they are high-value when tracing stack growth, VM512 masks, or GOT setup.
  - `foldImmediate` is the main local peephole optimization in this file and shows which VE immediates are “cheap” enough to encode directly.

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.h`

Declares the VE target’s `VEInstrInfo` interface and a small target-specific instruction-flag namespace used by generated instruction records.

- Important symbols:
  - `namespace VEII`: defines per-instruction TSFlags bits:
    - `VE_Vector`: marks vector instructions.
    - `VE_VLInUse`: marks instructions carrying vector-length information.
    - `VE_VLShift` / `VE_VLMask` and macros `HAS_VLINDEX`, `GET_VLINDEX`: extract the operand index holding VL metadata from packed flags.
  - `class VEInstrInfo : public VEGenInstrInfo`:
    - owns `const VERegisterInfo RI`.
    - exposes overrides for branch analysis/modification, physical register copy, stack spill/reload detection and emission, immediate folding, global base register retrieval, and post-RA pseudo expansion.
    - declares helper entry points `expandExtendStackPseudo` and `expandGetStackTopPseudo`.

- Dependencies and configuration:
  - Includes `VERegisterInfo.h` and LLVM `TargetInstrInfo.h`.
  - Includes generated `VEGenInstrInfo.inc`, so the class extends TableGen-generated opcode/instruction metadata.
  - Forward-declares `VESubtarget`; constructor requires it to initialize the generated base.

- Integration role:
  - This header is the contract between LLVM generic codegen and VE’s concrete instruction semantics.
  - The `VEII` TSFlags definitions must match `VEInstrFormats.td` consumers/producers, because generated MC/instruction descriptors will expose these bits to later passes.

- Risks / edge cases visible here:
  - `VEII` comments mention the VL index encoding must match TableGen definitions; any mismatch would silently corrupt vector-length operand interpretation.
  - The public API exposes target behavior at several pipeline stages; incorrect override behavior in the `.cpp` will affect register allocation, CFG simplification, and pseudo lowering broadly.

- Study notes:
  - This file is small but important for orientation: it tells you which VE behaviors are custom in C++ rather than purely declarative in TableGen.
  - The TSFlags helpers are a good anchor when following vector instruction handling in generated descriptors or later MIR passes.

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.td`

Primary TableGen source for VE instruction definitions, operands, DAG patterns, pseudo instructions, and many target-lowering rules. It defines both the instruction encoding surface and much of instruction selection behavior.

- Purpose and structure:
  - Declares immediate transforms (`ULO7`, `LO7`, `MIMM`, `LO32`, `HI32`, FP variants), condition-code transforms (`icond2cc`, `fcond2cc`, swapped forms), operand classes, addressing modes, SDNodes, TSFlag-related metadata consumers, multiclasses, concrete instruction families, pseudos, and scalar/vector pattern matches.
  - Includes `VEInstrFormats.td` first, then later `VEInstrVec.td`, `VEInstrIntrinsicVL.td`, `VEInstrPatternsVec.td`, `VVPInstrPatternsVec.td`.

- Important symbols/configuration:
  - Immediate model:
    - VE uses `simm7`, `uimm7`, `mimm`, and `simm32`; comments explain `mimm`’s special sequential-bit encoding and FP-immediate reuse.
    - `ORim`, `LEAzii`, `LEASL*` are intentionally marked as move-immediate style instructions (`isMoveImm = 1`) to enable later folding/rematerialization.
  - Condition code and rounding mode constants:
    - `CC_*` values and `RD_*` values must stay synchronized with backend enums/decoders.
  - Addressing:
    - Defines ASX/AS operand families (`MEMrri`, `MEMrii`, `MEMzri`, `MEMzii`, plus AS/RRM/HM variants) and complex patterns `ADDR*`.
  - Instruction multiclasses:
    - `RRm`, `RRNCm`, `RRFm`, `RRIm`, `RRCMOVm`, `BCRm`, `BCm`, `LOADm`, `STOREm`, `RRCASm`, etc. factor the VE ISA heavily; many opcode families are generated from these.
  - Concrete instruction groups visible here:
    - scalar loads/stores, `LEA`, atomics/CAS, fences, integer arithmetic, logical ops, shifts, FP arithmetic/conversions, branches/calls/returns, communication-register ops, host-memory ops.
  - Pseudos:
    - `LDQrii`, `STQrii`, `GETGOT`, `GETFUNPLT`, `GETTLSADDR`, `ADJCALLSTACKDOWN/UP`, `EXTEND_STACK`, `EXTEND_STACK_GUARD`, `GETSTACKTOP`, and SJLJ EH pseudos.
  - Pattern coverage:
    - immediate materialization, address construction with `VEhi`/`VElo`, scalar casts/extensions, extload/truncstore/atomic lowering, `brcc`, `setcc`, generic `cmov`, bitcasts, and vector-specific includes.

- Dependencies and integration role:
  - This file is the declarative core consumed by TableGen to generate `VEGenInstrInfo` and related descriptors used by the C++ backend.
  - The C++ `VEInstrInfo.cpp` logic depends directly on opcode naming conventions produced here, especially branch family names (`BRCFLrr`, `BRCFLa_t`, etc.), move-immediate flags, pseudo op names, and register-class distinctions.
  - Several decoder/parser/print method names (`DecodeSIMM7`, `parseMImmOperand`, `printMemASXOperand`, `DecodeBranchCondition`, etc.) imply coupling to assembler/disassembler support outside this prompt.

- Risks / edge cases visible here:
  - Many enum/value sync requirements are comment-documented rather than mechanically enforced: `CC_*`, `RD_*`, and TSFlags must match C++ enums/format definitions.
  - Opcode-family naming is relied on by C++ helper logic; renaming generated defs would break branch analysis or pseudo expansion.
  - Some comments note incomplete or specialized behavior, such as rare usefulness of FP immediates and custom lowering for stack growth/TLS/PIC.
  - One visible truncstore pattern maps `truncstorei32` zii to `ST1Bzii`; if intentional it is non-obvious and worth verifying during deeper study because neighboring patterns use `STL*`.
  - Extensive use of `Pseudo` plus post-RA/custom inserter hooks means not all semantics are visible in this file alone.

- Study notes:
  - Read top-down once for the operand/immediate model, then jump to multiclasses; most concrete instructions are concise instantiations of those templates.
  - For branch/cmov/fold-immediate behavior, compare these generated opcode families against `VEInstrInfo.cpp`.
  - The best “mental model” split is: TableGen handles encoding/pattern selection, while later C++ hooks finish CFG-sensitive, ABI-sensitive, and post-RA expansions.
