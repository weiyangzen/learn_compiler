## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.cpp`

Partial chunk of PowerPC SelectionDAG lowering. It covers ABI call/argument lowering, returns, stack/dynamic allocation helpers, scalar and vector custom lowering, Power ISA feature-gated optimizations, intrinsic lowering, atomics, and Dense Math/MMA vector memory handling.

**Purpose and Integration Role**

This code is backend ABI and instruction-selection glue for LLVM’s PowerPC target. It maps LLVM IR/SelectionDAG operations into PPC-specific DAG nodes (`PPCISD::*`) or machine nodes (`PPC::*`) based on ABI, calling convention, endianness, pointer width, and subtarget features. The output feeds later instruction selection and frame lowering.

Major integration points visible:

- `PPCTargetLowering::LowerCall_AIX` and `LowerFormalArguments_AIX` implement AIX argument passing, stack layout, parameter save area handling, varargs, byval aggregates, and live-in register setup.
- `LowerReturn` and `CanLowerReturn` integrate with return CC assignment via `RetCC_PPC` / `RetCC_PPC_Cold`.
- Many `Lower*` functions custom-lower generic ISD nodes into PPC-specific DAG nodes.
- Vector lowering paths rely heavily on Altivec/VSX/P8/P9/P10/ISA Future feature checks.
- Memory lowering uses `MachineMemOperand`, `MachinePointerInfo`, fixed stack objects, token factors, and custom memory intrinsics.

**Important Symbols and Behavior**

- `CC_AIX`: central AIX calling convention assignment function. Handles GPR/FPR/VR allocation, parameter save area reservation, byval alignment, varargs float/vector duplication, and custom locations.
- `isGPRShadowAligned`: models AIX parameter save area alignment for GPR shadows; important for aligned byval/vector varargs.
- `getRegClassForSVT`: maps simple value types to PPC register classes for formal arguments.
- `mapArgRegToOffsetAIX`: maps AIX argument GPRs to stack parameter save area offsets.
- `LowerFormalArguments_AIX`: materializes incoming args from live-ins or stack, handles `save-reg-params`, varargs spill area, byval fixed objects, custom vector vararg locations, and parameter type metadata in `PPCFunctionInfo`.
- `LowerCall_AIX`: emits outgoing AIX call argument setup, including byval left-justification, vararg float/vector custom handling, TOC save for indirect calls, and `FinishCall`.
- `LowerSELECT_CC`: lowers eligible FP selects to `PPCISD::FSEL`, P9 min/max compare ops, or falls back for unsupported/unsafe cases.
- `convertFPToInt`, `LowerFP_TO_INT*`, `convertIntToFP`, `LowerINT_TO_FP*`: implement PPC-specific FP/int conversion sequences using direct moves, stack reuse, strict FP variants, FPCVT/LFIWAX/STFIWX, and ppcf128 special cases.
- `LowerBUILD_VECTOR`, `LowerVECTOR_SHUFFLE`, `LowerVPERM`: large vector constant, splat, shuffle, and permute lowering decision logic.
- `LowerINTRINSIC_WO_CHAIN` / `LowerINTRINSIC_VOID`: custom-lower many PPC intrinsics including rotate-mask builtins, BCD ops, MMA/Dense Math extract/insert, vector comparisons, thread pointer, test data class, ppcf128/f128 conversions, and cfence.
- `LowerVectorLoad` / `LowerVectorStore` plus DMF variants: split or assemble pair/accumulator/DMR register memory operations, with endian-aware ordering.
- `LowerATOMIC_CMP_SWAP` and `LowerATOMIC_LOAD_STORE`: handle narrow CAS zero-extension and i128 atomic load/store intrinsic expansion.
- `LowerIS_FPCLASS` / `getDataClassTest`: lower `IS_FPCLASS` via Power9 test-data-class instructions, with extra logic for normal and quiet/signaling NaN classification.

**Configuration and Feature Gates**

Behavior depends on:

- ABI/calling convention: AIX vs visible earlier SVR4/ELFv2 call path, `CallingConv::C`, `Cold`, `Fast`.
- Target width and endianness: `Subtarget.isPPC64()`, `Subtarget.isLittleEndian()`.
- ISA/features: `hasVSX`, `hasP8Vector`, `hasP8Altivec`, `hasP9Vector`, `hasP9Altivec`, `hasP10Vector`, `hasPrefixInstrs`, `isISA3_0`, `isISA3_1`, `isISAFuture`, `hasDirectMove`, `hasFPCVT`, `hasLFIWAX`, `hasSTFIWX`, `hasMMA`, `pairedVectorMemops`.
- Floating mode constraints: strict FP opcodes, `hasNoFPExcept`, `hasNoNaNs`, `hasNoInfs`, soft-float unsupported on AIX.
- Global/target options visible: `GuaranteedTailCallOpt`, `DisablePerfectShuffle`, `DisableP10StoreForward`, `DisableAutoPairedVecSt`.

**Dependencies**

Visible dependencies include LLVM CodeGen and DAG infrastructure: `SelectionDAG`, `SDValue`, `SDLoc`, `CCState`, `CCValAssign`, `MachineFunction`, `MachineFrameInfo`, `MachineMemOperand`, `MachinePointerInfo`, `TargetRegisterClass`, `APInt`, `APFloat`, `EVT`, `MVT`, and PPC-specific classes/enums such as `PPCSubtarget`, `PPCFunctionInfo`, `PPCFrameLowering`, `PPCISD`, `PPC::*` registers/opcodes, and `Intrinsic::ppc_*`.

The code also depends on helpers not defined in the chunk, such as `FinishCall`, `createMemcpyOutsideCallSeq`, `LowerMemOpCallTo`, `EnsureStackAlignment`, `combineVectorShuffle`, `combineBVLoadsSpecialValue`, `peekThroughBitcasts`, `hasInlineStackProbe`, and PPC shuffle-mask predicates.

**Risks and Edge Cases**

- ABI correctness is fragile: AIX byval alignment, left/right justification, vararg duplication, GPR shadowing, and parameter save area offsets must match external compiler/runtime expectations.
- Endianness affects many paths: byval placement, f32 stack slots, vector shuffle masks, splat indices, DMR/MMA register ordering, and ppcf128/f128 layout.
- Custom `CCValAssign::needsCustom()` paths assume adjacent custom locations in `ArgLocs`; malformed assignment order would break assertions or produce wrong args.
- Several unsupported modes fatal-error: AIX `f128`, AIX soft float, AIX guaranteed tail calls, AIX patchpoints.
- Memory ordering for load reuse is subtle. `canReuseLoadAddress` rewires chains via `makeEquivalentMemoryOrdering`; mistakes can miscompile around intervening stores.
- Strict FP paths require chain propagation. Some helpers explicitly avoid reuse for strict FP.
- Vector shuffle lowering contains many ISA-specific shortcuts; incorrect mask recognition can produce wrong lane ordering, especially on little-endian.
- There are visible assert conditions that appear suspicious in the chunk: `Idx->getSExtValue() >= 0 || Idx->getSExtValue() <= 3` accepts all integers logically; likely intended `&&`.
- Some comments note known quality issues: byval `memcpy` overuse, inefficient small aggregate handling, possible future optimization for byval register stores, and fallback/libcall cases.

**Study Notes**

Read this chunk as several subsystems rather than one flow:

1. ABI lowering: start with `CC_AIX`, then compare caller `LowerCall_AIX` with callee `LowerFormalArguments_AIX`.
2. Scalar custom lowering: returns, stack restore/dynamic alloc, `i1` load/store/truncate, FP/int conversion, rounding, shifts, overflow.
3. Vector lowering: build-vector constants, splats, shuffle recognition, VPERM lowering, vector compares, vector loads/stores.
4. Intrinsic lowering: maps frontend/builtin intrinsics into PPC nodes or machine instructions.
5. Feature-gated optimization: most transformations are conditional on subtarget flags and often preserve generic `Op` when instruction selection can handle it directly.
