## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp`

Visible chunk implements the front half of LLVM GlobalISel’s `LegalizerHelper`, the per-instruction transformer used by legalization to turn illegal generic MIR into legal, lower-level generic MIR, libcalls, or target-custom legal forms.

**Purpose and Role**

`LegalizerHelper::legalizeInstrStep` is the main dispatcher. It queries `LegalizerInfo::getAction` and routes each instruction to `libcall`, `narrowScalar`, `widenScalar`, `bitcast`, `lower`, `fewerElementsVector`, `moreElementsVector`, or target custom legalization. It coordinates with `MachineIRBuilder`, `MachineRegisterInfo`, `TargetLowering`, `CallLowering`, and `GISelChangeObserver`.

**Important Symbols**

- `LegalizerHelper` constructors wire `MIRBuilder`, `Observer`, `MRI`, `LI`, `TLI`, optional `Libcalls`, and optional value tracking.
- Type decomposition helpers:
  - `getNarrowTypeBreakDown`
  - `insertParts`
  - `extractGCDType`
  - `buildLCMMergePieces`
  - `buildWidenedRemergeToDst`
  - `mergeMixedSubvectors`
- Libcall machinery:
  - `getRTLibDesc`
  - `createLibcall`
  - `simpleLibcall`
  - `conversionLibcall`
  - `createMemLibcall`
  - `createAtomicLibcall`
  - `createFCMPLibcall`
  - FP environment/mode helpers: `createGetStateLibcall`, `createSetStateLibcall`, `createResetStateLibcall`
- Scalar legalization:
  - `narrowScalar`
  - `widenScalar`
  - focused helpers for shifts, merges, extracts, inserts, overflow arithmetic, saturated arithmetic, multiply overflow, and vector/scalar casts.
- Lowering:
  - `lower`
  - `lowerLoad`
  - `lowerStore`
  - `lowerBitcast`
  - `lowerConstant`
  - `lowerFConstant`
- Vector legalization:
  - `fewerElementsVector`
  - `moreElementsVector`
  - shuffle/elements helpers
  - reduction helpers
- Memory helpers:
  - `getStackTemporaryAlignment`
  - `createStackTemporary`
  - `createStackStoreLoad`
  - `reduceLoadStoreWidth`
  - `scalarizeVectorBooleanStore`

**Dependencies**

This file depends heavily on LLVM CodeGen GlobalISel infrastructure: `MachineIRBuilder`, `GenericMachineInstrs`, `LegalizerInfo`, `CallLowering`, `GISelValueTracking`, `MIPatternMatch`, `MachineMemOperand`, `MachineFrameInfo`, `TargetLowering`, `RuntimeLibcallUtil`, and `LowLevelTypeUtils`. It also uses IR-level types and predicates from `llvm/IR/Instructions.h` and APInt/math utilities.

**Configuration and ABI-Relevant Behavior**

Libcall lowering maps generic opcodes and LLT bit widths to `RTLIB::Libcall` entries. Supported widths are explicit and narrow: integer libcalls commonly support 32/64/128; floating libcalls commonly support 32/64/80/128. Call ABI handling is delegated to `CallLowering`, with calling convention selected from `LibcallLoweringInfo`.

Tail-call libcall conversion is conservative through `isLibCallInTailPosition`, checking return attributes, following copies/returns, and special casing memory libcalls. Memory libcalls mark returned destination arguments for `memcpy`, `memmove`, and `memset`.

Stack temporaries are used for `sincos`, `modf`, FP state functions, and generic store-load conversions. Alignment is derived from power-of-two byte size with optional minimum alignment.

**Key Implementation Patterns**

Scalar narrowing frequently decomposes values using `G_UNMERGE_VALUES`, performs operations on pieces, then rebuilds with merge-like instructions. Scalar widening wraps source operands in extensions, changes destination registers to temporary wide registers, then truncates or casts back.

Vector fewer-elements legalization splits operands into smaller vectors or scalars, emits equivalent per-piece operations, then merges results. It has generic multi-element handling for many opcodes, with special handling for PHIs, reductions, shuffles, bitcasts, load/store width reduction, and extract/insert element cases.

Load/store lowering is careful about memory type size versus byte storage size, non-power-of-two widths, endianness, alignment, and vector memory types. Big-endian support is explicitly missing for some load splitting paths.

Multiway shift narrowing is notable: for wide scalar shifts with many target-sized parts, it can split directly into many pieces rather than recursively halving. Constant shifts use direct source-part selection; variable shifts build select chains over word-shift cases and combine intra-word carry bits.

**Risks and Sharp Edges**

Several paths return `UnableToLegalize` for vectors, non-integral pointer address spaces, big-endian lowering, atomics in width reduction, unsupported widths, or irregular element counts. Many helpers rely on exact divisibility, power-of-two sizes, byte-sized narrow types, or matching scalar/vector element types.

Some assumptions are visible and important:
- `createResetStateLibcall` assumes default FP state pointer value is `-1`, requiring target custom lowering if false.
- `lowerLoad` says big-endian splitting is not implemented.
- Non-integral pointer address spaces block scalar coercion and some unmerge/extract widening.
- `getNeutralElementForVecReduce` asserts unimplemented for `G_VECREDUCE_FMINIMUM` and `G_VECREDUCE_FMAXIMUM`.
- Tail-call libcall deletion removes following copy/return/debug instructions and uses `LostDebugLocObserver` checkpoints.

**Study Notes**

This chunk is best read as a legalization strategy catalog. The recurring model is: preserve MIR semantics while changing types into legal target-supported forms using generic artifacts that later combines or instruction selection should simplify. For research, pay close attention to where the helper mutates instructions in place under `Observer.changingInstr/changedInstr` versus where it emits replacement MIR and erases the original instruction. The visible file ends mid-`narrowScalarAddSub`, so arithmetic carry-chain narrowing is only partially visible here.
