## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVISelLowering.cpp`

**Purpose:**  
This chunk implements late `RISCVTargetLowering` hooks for SelectionDAG/GISel interop, ABI register copy handling, vector/fixed-vector register part conversion, stack protector access, memory-operation legality, KCFI checks, atomic fence policy, stack probing, and target cost/legalization preferences.

**Important symbols and behavior:**

- `joinRegisterPartsIntoValue(...)`: reconstructs values from register parts, including inline-asm GPR pairs, rv32 `zdinx` `f64`, ABI `f16`/`bf16` passed as `f32`, and fixed-vector values carried in scalable RVV containers.
- Preceding visible logic for splitting values into parts handles tuple insertion and fixed-length vector to scalable vector conversion.
- `isIntDivCheap(...)`: treats integer division as cheap only under `minsize`, scalar-only, and within supported div/rem width.
- `finalizeLowering(...)`: computes max call frame size before delegating to base lowering.
- `preferScalarizeSplat(...)`: avoids scalarizing `zero_extend`/`sign_extend` splats to preserve widening instruction matches.
- `getIRStackGuard(...)`: uses target-specific TLS stack guard offsets for Fuchsia, Android, and explicit `"tls"` stack protector guard configuration.
- `isLegalStridedLoadStore(...)` / `isLegalFirstFaultLoad(...)`: gate RVV memory operations on V support, fixed-vector RVV enablement where relevant, legal element types, and unaligned-vector-memory policy.
- `EmitKCFICheck(...)`: inserts `RISCV::KCFI_CHECK` before supported indirect call/tail-call pseudos and marks the target register non-renamable.
- `getRegisterByName(...)`: resolves asm register names and rejects registers that are not reserved by ABI/user policy.
- `getTargetMMOFlags(...)`: maps LLVM nontemporal metadata into RISC-V-specific `MachineMemOperand` flag bits.
- `isCtpopFast(...)` / `getCustomCtpopCost(...)`: expose scalar/vector population count profitability based on `cpop`-like extensions or `Zvbb`.
- `shouldInsertFencesForAtomic(...)`: selects fence insertion behavior for load/store atomics depending on `Zalasr`, `Ztso`, and seq-cst semantics.
- `fallBackToDAGISel(...)`: allows GISel for selected scalar/vector operations and RVV intrinsics, but falls back for tuple types, struct-return RVV intrinsics, and many scalable-type cases.
- `BuildSDIVPow2(...)`: optionally lowers signed division by power-of-two using conditional-move-style expansion when division is not cheap and short forward branch IALU support exists.
- `findRepresentativeClass(...)`: normalizes small integer VTs to XLen and `f16`/`bf16` to `f32` when finding register classes.
- `hasInlineStackProbe(...)`, `getStackProbeSize(...)`, `lowerDYNAMIC_STACKALLOC(...)`, `emitDynamicProbedAlloc(...)`: implement inline stack probing for dynamic allocas using `RISCVISD::PROBED_ALLOCA` and a generated probing loop.
- `getRoundingControlRegisters()`: exposes `FRM` and `FFLAGS` when floating-point or Zfinx support is present.
- `isReassocProfitable(...)`: blocks reassociation that would hide vector multiply-accumulate opportunities.

**Dependencies and generated inputs:**

- Uses LLVM SelectionDAG, MachineFunction, MachineBasicBlock, MachineMemOperand, IRBuilder, Intrinsic, metadata, and TargetLowering APIs.
- Depends heavily on `RISCVSubtarget`, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVMachineFunctionInfo`, and RISC-V extension predicates such as `hasVInstructions`, `hasStdExtZalasr`, `hasStdExtZtso`, `hasStdExtZvbb`, `hasCPOPLike`, and `hasShortForwardBranchIALU`.
- Includes generated matcher/table files:
  - `RISCVGenAsmMatcher.inc`
  - `RISCVGenSearchableTables.inc`

**Integration role:**  
This is target-lowering glue between LLVM IR/SelectionDAG/GISel and RISC-V machine code. The visible code controls ABI-sensitive value packing, RVV legality, target-specific metadata propagation, stack safety instrumentation, KCFI lowering, atomic lowering strategy, and generated machine-basic-block expansion for probed dynamic stack allocation.

**Risks and edge cases:**

- Vector register part conversion relies on precise scalable/fixed vector bit-size divisibility and matching element-size assumptions; incorrect container sizing could miscompile ABI copies.
- Stack guard TLS offsets are hard-coded for Fuchsia and Android; correctness depends on platform ABI stability.
- `getRegisterByName` intentionally fatal-errors on non-reserved registers, which is important for inline asm/global register use but can surprise callers.
- Nontemporal metadata handling assumes a valid RISC-V domain value in range `1..5`; invalid metadata triggers assertion behavior.
- `shouldInsertFencesForAtomic` has nuanced behavior for `Zalasr + Ztso`, especially seq-cst load/store exceptions.
- `emitDynamicProbedAlloc` mutates CFG and stack pointer directly; successor/PHI transfer and probe-size alignment are correctness-critical.

**Study notes:**

- Read this chunk alongside the corresponding declarations in `RISCVISelLowering.h` and RISC-V pseudo instruction definitions to understand custom `RISCVISD::*` nodes.
- The fixed-length vector handling shows LLVM’s common RVV strategy: convert fixed vectors into scalable containers for register transport, then extract/convert back.
- The stack probing path is split into DAG lowering (`PROBED_ALLOCA`) and machine-instruction expansion (`emitDynamicProbedAlloc`), which is a useful pattern for target-specific CFG-generating pseudos.
- GISel support is deliberately partial here; `fallBackToDAGISel` documents which operations are considered ready and which scalable/RVV cases still require DAG selection.
