## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp`

This chunk implements AArch64 GlobalISel instruction-selection helpers, mostly for address modes, immediate encodings, shifted/extended register operands, fixed-point SIMD operands, pointer-authenticated globals, and PHI register-bank cleanup.

Important symbols and behavior:

- Pointer-auth global selection recognizes `G_PTR_ADD`, `G_GLOBAL_VALUE`, and `AArch64::G_ADD_LOW`, classifies references with `STI.ClassifyGlobalReference`, and emits `MOVaddrPAC`, `LOADgotPAC`, or `LOADauthptrstatic`.
- `SelectTable` lowers table lookup forms by building a Q tuple with `createQTuple`, selecting opcode by vector type, then constraining operands.
- Immediate selectors include `selectShiftA_32/64`, `selectShiftB_32/64`, `selectArithImmed`, `selectNegArithImmed`, and `select12BitValueWithLeftShift`.
- Addressing-mode selectors include `selectAddrModeXRO`, `selectAddrModeWRO`, `selectAddrModeIndexed`, `selectAddrModeUnscaled`, `selectAddrModeRegisterOffset`, `selectAddrModeShiftedExtendXReg`, and `tryFoldAddLowIntoImm`.
- Register operand selectors include `selectShiftedRegister`, `selectArithExtendedRegister`, `selectExtractHigh`, and helpers `getExtendTypeForInst`, `moveScalarRegClass`, `isWorthFoldingIntoExtendedReg`.
- Fixed-point vector conversion support is handled by `selectCVTFixedPointVecBase`, `selectCVTFixedPointVec`, `selectCVTFixedPosRecipOperandVec`, and renderer wrappers.
- Renderers convert matched constants into encoded operands: logical immediates, FP immediates, UBSan trap immediates, trunc immediates, and SIMD modified immediates.
- `processPHIs` and `fixupPHIOpBanks` repair heterogenous GPR/FPR bank operands for narrow scalar `G_PHI`s by inserting cross-bank copies.

Dependencies visible in the chunk:

- LLVM GlobalISel APIs: `MachineInstr`, `MachineOperand`, `MachineRegisterInfo`, `MachineIRBuilder`, `MachineInstrBuilder`, `InstructionSelector::ComplexRendererFns`.
- AArch64 target APIs and enums: `AArch64`, `AArch64_AM`, `AArch64II`, `AArch64RegisterBankInfo`, `AArch64Subtarget`, `AArch64TargetMachine`.
- Generic opcodes: `G_PTR_ADD`, `G_CONSTANT`, `G_GLOBAL_VALUE`, `G_SHL`, `G_MUL`, `G_ZEXT`, `G_SEXT`, `G_ANYEXT`, `G_AND`, `G_FRAME_INDEX`, `G_PHI`, etc.
- LLVM utilities: `APInt`, `APFloat`, `SmallVector`, `std::optional`, `Log2_32`, `llvm::has_single_bit`, `all_of`.

Integration role:

- These helpers are called by generated or hand-written GlobalISel patterns to render AArch64 machine operands and choose legal/profitable target forms.
- The address-mode code decides when generic pointer arithmetic can be folded into AArch64 load/store operands.
- The immediate renderers bridge generic constants to AArch64 encoding-specific operands.
- PHI bank repair runs over a `MachineFunction` before final selection constraints require consistent register-bank usage.
- The file ends with `createAArch64InstructionSelector`, the factory used to instantiate this selector for the AArch64 backend.

Risks and edge cases:

- Profitability decisions are intentionally heuristic: folding depends on use count, opt-size, memory-only uses, and `STI.hasAddrLSLSlow14()`.
- Pointer-auth global handling has fatal errors for weak ptrauth globals with offsets or address discrimination.
- Several selectors assume specific operand shapes after opcode checks; malformed MIR or unexpected generic forms can fail matching or hit asserts.
- `selectAddrModeIndexed` has a Darwin-specific PRFM relocation exception.
- `tryFoldAddLowIntoImm` only handles small code model `ADRP + G_ADD_LOW` and rejects TLS or under-aligned globals.
- `isDef32` conservatively excludes copies, bitcasts, truncs, and PHIs because they may not zero high bits.
- `fixupPHIOpBanks` inserts copies after PHIs in defining blocks; placement correctness is important for MIR validity.

Study notes:

- This chunk is useful for understanding how GlobalISel maps generic pointer arithmetic into AArch64’s rich addressing modes.
- Pay close attention to the renderer lambdas: they do not emit instructions themselves, but add operands to instructions selected elsewhere.
- The `isWorthFoldingIntoExtendedReg` family is the key profitability gate for avoiding repeated computation when folding shifts/extensions.
- Address selectors distinguish scaled unsigned immediates, unscaled signed immediates, X-register offsets, and W-register extended offsets.
- The code frequently looks through copies/constants but remains conservative when an immediate, one-def property, or register bank is uncertain.
