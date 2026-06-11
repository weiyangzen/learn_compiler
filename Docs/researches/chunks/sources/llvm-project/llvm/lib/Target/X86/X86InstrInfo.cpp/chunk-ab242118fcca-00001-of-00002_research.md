## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.cpp`

Purpose: Implements much of LLVM’s X86 `TargetInstrInfo` behavior: instruction classification, rematerialization, branch analysis/insertion/removal, commuting, register copies, stack spills/reloads, pseudo expansion, immediate folding, compare optimization, and memory-operand folding.

Important symbols/configuration:
- `X86InstrInfo::X86InstrInfo` wires target-specific call-frame pseudos and return opcodes based on subtarget bitness.
- Hidden `cl::opt`s: `disable-spill-fusing`, `print-failed-fuse-candidates`, `remat-pic-stub-load`, `partial-reg-update-clearance`, `undef-reg-clearance`.
- APX/EGPR/NF/NDD support appears throughout: `hasEGPR`, `hasNF`, `hasNDD`, `hasNDDI`, `hasNDDM`, EVEX variants, `getNFVariant`, `getNonNDVariant`.
- Stack-slot recognition is split across opcode tables: `isFrameLoadOpcode`, `isFrameStoreOpcode`, `isFrameOperand`, `isLoadFromStackSlot*`, `isStoreToStackSlot*`.
- Condition helpers include `getCondFromMI`, `GetOppositeBranchCondition`, `getSwappedCondition`, `getX86ConditionCode`, `getCMovOpcode`, and VPCMP/VCMP immediate swapping helpers.
- Pseudo expansion is centralized in `expandPostRAPseudo`, covering zero/all-ones vector pseudos, `MOV32r0`, `RDFLAGS/WRFLAGS`, stack guard loads, no-VLX spill pseudos, AMX tile spill helpers, and dependency-breaking pseudo forms.
- Memory folding uses generated fold tables via `lookupFoldTable` / `lookupTwoAddrFoldTable` and custom paths in `foldMemoryOperandCustom`.

Dependencies:
- Heavily depends on generated files: `X86GenInstrInfo.inc` and `X86GenInstrMapping.inc`.
- Uses X86 backend helpers: `X86InstrBuilder.h`, `X86InstrFoldTables.h`, `X86MachineFunctionInfo`, `X86Subtarget`, `X86RegisterInfo`.
- Integrates with LLVM CodeGen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `VirtRegMap`, `MachineFrameInfo`, `LivePhysRegs`, constant pools, and branch predicates.

Integration role:
- This file is a central policy layer between generic LLVM machine passes and X86-specific instruction encodings.
- Register allocation, peephole optimization, branch folding, if-conversion, spill/reload emission, rematerialization, post-RA pseudo expansion, and false-dependency breaking all call into these routines.
- ABI/binary-tooling relevance is high: it chooses exact opcodes, stack adjustments, CFI emission around push/pop materialization, relocation-sensitive transformations, tail-call forms, and address legality checks.

Risks:
- Many transforms are legality-sensitive around EFLAGS liveness. Examples include rematerializing flag-clobbering pseudos, removing redundant compares, converting ALU ops to LEA, and folding immediates into flag-setting ops.
- Relocation handling is explicitly guarded: TLS relocations may relax `ADD` to `LEA`, and APX relocation support controls NF conversion for memory add instructions.
- Subtarget feature checks are critical. Incorrect AVX/AVX512/VLX/EGPR/BWI/AMX assumptions can select unencodable or semantically wrong instructions.
- Memory folding must respect alignment, object size, stack realignment, partial-register updates, undef source dependencies, and special call/KCFI cases.
- The visible chunk ends mid-`foldMemoryOperandImpl`, so later handling of multi-operand frame-index folding is not available here.

Study notes:
- `convertToThreeAddress` is mostly about replacing two-address arithmetic with `LEA` when flags are dead, including special handling for 8/16-bit ops through temporary wider registers.
- `commuteInstructionImpl` is broader than swapping operands: many instructions require opcode changes or immediate rewrites, especially FMA3, VPTERNLOG, blends, compares, VPERMI2/VPERMT2, and conditional moves.
- `optimizeCompareInstr` is one of the densest routines. It can replace dead-result `SUB` with `CMP`, reuse earlier EFLAGS producers, update downstream condition codes, convert intervening flag-defining ops to NF variants, and add EFLAGS live-ins across predecessor chains.
- Spill/reload opcode selection is register-class and alignment driven, with special cases for mask registers, x87, FP16, AVX512 no-VLX extended registers, and AMX tiles.
- False dependency mitigation is split between detection (`hasPartialRegUpdate`, `hasUndefRegUpdate`) and insertion (`breakPartialRegDependency`), with subtarget-specific heuristics controlling when dependency-breaking instructions are wanted.
