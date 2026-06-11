## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.cpp`
Implements PowerPC-specific `TargetTransformInfo` behavior used by LLVM mid-end cost modeling and legality queries. The file is mostly about steering loop transforms, vectorization, masked memory lowering, and immediate-cost decisions based on `PPCSubtarget` capabilities.

Important symbols/configuration:
- Hidden CLI knobs: `ppc-evl`, `ppc-pwr9-evl`, `ppc-vec-mask-cost`, `disable-ppc-constant-hoisting`, `ppc-enable-coldcc`, `ppc-lsr-no-insns-cost`, `min-ctr-loop-threshold`.
- `instCombineIntrinsic` canonicalizes PPC intrinsics into generic IR loads/stores/shuffles when safe, notably `lvx/stvx`, VSX loads/stores, and constant `vperm`.
- Immediate cost hooks: `getIntImmCost*` encode PPC-specific cheap-immediate cases such as 16-bit immediates, shifted 32-bit forms, rotate-and-mask patterns, and zero-comparison special cases.
- Vector/memory cost hooks: `vectorCostAdjustmentFactor`, `getVectorInstrCost`, `getMemoryOpCost`, `getInterleavedMemoryOpCost`, `getMemIntrinsicInstrCost`.
- Loop and ABI hooks: `isHardwareLoopProfitable`, `getUnrollingPreferences`, `canSaveCmp`, `areInlineCompatible`, `areTypesABICompatible`.

Dependencies:
- Uses `PPCSubtarget`, `PPCTargetMachine`, `PPCTargetLowering`, generic `BasicTTIImplBase`, `TargetSchedModel`, `ScalarEvolution`, `CodeMetrics`, `TargetLibraryInfo`, `VPIntrinsic`, and `HardwareLoopInfo`.
- Relies on data layout endianness for `vperm` lowering and vector-index cost rules.

Integration role:
- Feeds profitability/legality answers to vectorizer, unroller, LSR, InstCombine, hardware loop formation, memcmp expansion, masked load/store lowering, and inliner/ABI-related transforms.
- Acts as the PPC policy layer above generic TTI defaults, often delegating back to `BaseT` after PPC-specific adjustments.

Risks:
- Many heuristics are hidden behind command-line flags and CPU-directive checks; behavior can vary sharply across POWER generations.
- MMA types are intentionally treated as invalid/high-cost to avoid optimizer synthesis; callers must respect invalid/max costs.
- `areInlineCompatible` requires exact feature-bit equality, which is conservative and may block otherwise-safe inlining.
- Some costs are clearly heuristic (`mtctr` latency approximation, `P9PipelineFlushEstimate`, load-hit-store penalties, fixed prefetch distance).

Study notes:
- The EVL/VP path is narrow: only `vp_load`/`vp_store`, only PPC64, only specific vector element types, and only all-true masks.
- `getMemoryOpCost` is a good entry point for understanding how Altivec vs VSX alignment/misalignment tradeoffs are modeled.
- `isHardwareLoopProfitable` combines trip-count, instruction-count, intrinsic-presence, and branch-weight checks rather than a single threshold.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetTransformInfo.h`
Declares `PPCTTIImpl`, the PPC specialization of `BasicTTIImplBase`. This is the interface surface consumed by LLVM’s analysis/transform pipeline.

Important symbols/configuration:
- Core state: `const PPCSubtarget *ST;` and `const PPCTargetLowering *TLI;`.
- Declares overrides for scalar costs, vector costs, masked memory legality, VP legalization, ABI compatibility, loop preferences, and target mem intrinsic recognition.
- `enum PPCRegisterClass { GPRRC, FPRRC, VRRC, VSXRC }` exposes PPC-specific register classes to TTI queries.
- `P9PipelineFlushEstimate` is declared as a private constant but not used in the visible subset.

Dependencies:
- Includes `PPCTargetMachine.h`, `TargetTransformInfo.h`, `BasicTTIImpl.h`, and `TargetLowering.h`.
- Tied tightly to LLVM TTI APIs and PPC backend subtarget/lowering objects.

Integration role:
- This header is the contract between generic LLVM optimization passes and the PPC cost/legality implementation in the `.cpp`.
- Constructor binds the instance to a concrete `Function` and subtarget.

Risks:
- The class surface is large; behavior is distributed across many overrides, so missed overrides can silently fall back to generic cost models.
- Register-class naming and width APIs are PPC-specific and can affect generic vectorization/resource heuristics if inconsistent with backend reality.

Study notes:
- Compare this header against the `.cpp` to see which hooks PPC customizes versus which it inherits.
- `getPartialReductionCost` unconditionally returns invalid, signaling unsupported/custom handling for that cost query in this subset.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXFMAMutate.cpp`
Defines a late machine pass that rewrites VSX FMA instruction forms to eliminate redundant copies by switching from default A-form FMAs to alternate M-form FMAs when operand liveness makes that profitable.

Important symbols/configuration:
- Hidden default-off toggle in practice: `DisableVSXFMAMutate` is initialized `true`, so the pass does nothing unless explicitly enabled.
- Main pass class: `PPCVSXFMAMutate : MachineFunctionPass`.
- Core routine: `processBlock`, which scans MBBs, finds candidate FMAs via `PPC::getAltVSXFMAOpcode`, checks live intervals, kills, copy provenance, and rewrites operands/opcode.
- Uses `LiveIntervals`, `SlotIndexes`, and `MachineRegisterInfo` to verify and repair liveness after mutation.

Dependencies:
- Requires `LiveIntervalsWrapperPass`, `SlotIndexesWrapperPass`, `MachineDominatorTreeWrapperPass`; preserves those analyses plus `MachineBlockFrequencyInfoWrapperPass`.
- Depends on PPC opcode metadata and alternate-opcode mapping from `PPC::getAltVSXFMAOpcode`.

Integration role:
- Runs after register coalescing on machine IR, targeting register-pressure/copy cleanup not handled earlier.
- Adjusts both machine instruction operands and live intervals, so it is a codegen-stage peephole/legalization optimization.

Risks:
- File comment explicitly says cross-basic-block intervals are not handled well; that is why mutation is disabled by default.
- The transformation assumes local patterns and skips many edge cases, especially multiple addend-copy users or tricky physreg liveness.
- Liveness repair is manual and delicate: interval removal/recreation, value-number trimming, and physreg regunit extension.

Study notes:
- The profitable pattern is “copy into addend register, then FMA kills a multiplicand”; the pass rebinds the result to the killed multiplicand register and deletes the copy.
- Read the long example comments; they describe the canonical before/after machine-IR shape more clearly than the code alone.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXSwapRemoval.cpp`
Defines a machine pass for little-endian VSX codegen that removes redundant `xxswapd`-style swaps around certain vector loads/stores by treating lane-permuted computations as equivalent when all operations in the web are safe.

Important symbols/configuration:
- Data model: `PPCVSXSwapEntry` records per-instruction properties such as `IsLoad`, `IsStore`, `IsSwap`, `IsSwappable`, `MentionsPhysVR`, `SpecialHandling`, `WebRejected`, `WillRemove`.
- `SHValues` enumerates special-case rewrites, notably `SH_SPLAT`, `SH_XXPERMDI`, `SH_COPYWIDEN`.
- Main pipeline: `initialize` -> `gatherVectorInstructions` -> `formWebs` -> `recordUnoptimizableWebs` -> `markSwapsForRemoval` -> `removeSwaps`.

Dependencies:
- Uses `MachineFunctionPass`, `MachineRegisterInfo`, `MachineInstrBuilder`, `DenseMap`, and `EquivalenceClasses<int>`.
- Depends on PPC opcode knowledge, register classes (`VSRC`, `VRRC`, `VSFRC`, `VSSRC`), and subtarget predicate `needsSwapsForVSXMemOps()`.

Integration role:
- Runs in machine codegen for VSX little-endian targets where memory ops naturally invert doubleword order.
- Optimizes away swap pairs around `LXVD2X`/`STXVD2X`/`LXVW4X`/`STXVW4X` when the whole def-use web is lane-insensitive or specially repairable.

Risks:
- Correctness depends on conservative rejection. Webs are rejected on physreg mentions, partial-register mentions, unknown lane-sensitive ops, or malformed load/swap/store topology.
- Uses an owning raw pointer `EC` with manual `new/delete`; comment notes this as a workaround.
- Some instructions are explicitly unsupported even when theoretically repairable; missed opportunities are expected.

Study notes:
- The pass is built around equivalence classes of machine instructions, not registers or basic blocks.
- `XXPERMDI` is overloaded here: it can represent a true swap, a splat, or a general operand-order-sensitive permutation, each with different handling.
- `removeSwaps` does not delete load/store ops; it replaces removable swap instructions with plain `COPY`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXWACCCopy.cpp`
Defines a machine pass that legalizes copies between VSX registers and partially overlapping register classes, and also folds a specific two-copy WACC high-half pattern.

Important symbols/configuration:
- Pass class: `PPCVSXWACCCopy : MachineFunctionPass`.
- Helper predicates classify registers into `VSRC`, `VRRC`, `F8RC`, `VSFRC`, `VSSRC`.
- `processBlock` handles three rewrite classes:
  - non-VSX -> VSX full copy becomes `SUBREG_TO_REG` into a `VSLRC` virtual register,
  - VSX -> non-VSX full copy becomes copy to `VSLRC` plus subregister extraction,
  - `WACCRC` -> `WACC_HIRC` copy chains are bypassed to copy directly from `DMRRC.sub_wacc_hi`.

Dependencies:
- Uses `MachineFunctionPass`, `MachineInstrBuilder`, `MachineRegisterInfo`, and PPC register classes/subregister indices.
- Enabled only when subtarget has VSX.

Integration role:
- Sits in machine codegen as a legality/normalization pass for register copies that cannot remain as naive full-register copies because of overlapping register-file semantics.
- Also performs a small peephole on WACC high-half propagation.

Risks:
- Assertions assume only specific source/destination classes are involved; unexpected classes would fail hard in debug builds.
- The pass rewrites within a block while iterating; it relies on inserted instructions not invalidating the traversal pattern.
- No explicit analysis preservation beyond default.

Study notes:
- `VSLRCRegClass` is the bridge class used to express safe subregister movement between VSX and scalar-like overlapping classes.
- The WACC optimization is narrowly pattern-matched and only triggers when the source copy is unique and references `sub_wacc_hi`.

## `sources/llvm-project/llvm/lib/Target/PowerPC/TargetInfo/CMakeLists.txt`
CMake fragment defining the `LLVMPowerPCInfo` component library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMPowerPCInfo ...)`
- Source list contains only `PowerPCTargetInfo.cpp`.
- Links against `MC` and `Support`.
- Added to LLVM component `PowerPC`.

Dependencies:
- Build-time dependency on LLVM MC and Support components only.

Integration role:
- Builds the target-info layer for PowerPC target registration, separate from codegen/MC backend libraries.
- This is the library that exposes PowerPC target descriptors to the rest of LLVM.

Risks:
- Minimal file; the main maintenance risk is component wiring drift if source files or link dependencies change.

Study notes:
- This file shows the target-info layer is intentionally small and isolated from the larger PPC backend.

## `sources/llvm-project/llvm/lib/Target/PowerPC/TargetInfo/PowerPCTargetInfo.cpp`
Implements PowerPC target registration entry points for LLVM’s target registry.

Important symbols/configuration:
- Four singleton accessors: `getThePPC32Target`, `getThePPC32LETarget`, `getThePPC64Target`, `getThePPC64LETarget`.
- `LLVMInitializePowerPCTargetInfo()` registers triples `ppc`, `ppcle`, `ppc64`, `ppc64le` with names `ppc32`, `ppc32le`, `ppc64`, `ppc64le`.
- All registrations specify `HasJIT=true`.

Dependencies:
- Includes `TargetInfo/PowerPCTargetInfo.h`, `llvm/MC/TargetRegistry.h`, and `llvm/Support/Compiler.h`.
- Uses `RegisterTarget<Triple::...>` templates from LLVM MC.

Integration role:
- This is the ABI-visible target-info initialization hook called by LLVM to make PowerPC targets discoverable.
- It is foundational for target lookup before assembler/codegen layers are involved.

Risks:
- The function is pure registration glue; the main risk is mismatch between registered names/triples and the rest of LLVM’s target naming expectations.

Study notes:
- The static `Target` objects here are canonical singleton descriptors shared by later target initialization phases.

## `sources/llvm-project/llvm/lib/Target/PowerPC/TargetInfo/PowerPCTargetInfo.h`
Declares the target singleton accessors for PowerPC target registration.

Important symbols/configuration:
- Forward declares `class Target`.
- Declares `getThePPC32Target`, `getThePPC32LETarget`, `getThePPC64Target`, `getThePPC64LETarget`.

Dependencies:
- No heavy includes; this is a lightweight declaration header for the target-info layer.

Integration role:
- Provides the public declarations consumed by the registration implementation and any other code needing the PPC target singletons.

Risks:
- Very low risk; correctness mostly depends on keeping declarations in sync with the implementation.

Study notes:
- The header is intentionally minimal because target-info initialization should avoid unnecessary dependencies.

## `sources/llvm-project/llvm/lib/Target/RISCV/AsmParser/CMakeLists.txt`
CMake fragment defining the `LLVMRISCVAsmParser` component library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMRISCVAsmParser ...)`
- Source list contains `RISCVAsmParser.cpp`.
- Links against `MC`, `MCParser`, `RISCVDesc`, `RISCVInfo`, `Support`, `TargetParser`.
- Added to LLVM component `RISCV`.

Dependencies:
- Build-time dependency set indicates this library sits on top of generic MC parsing plus RISCV-specific descriptor/info libraries.

Integration role:
- Wires up the RISCV assembler parser as a distinct LLVM component library within the RISCV backend.

Risks:
- Build-only metadata; risks are dependency omissions or component misregistration rather than runtime logic issues.

Study notes:
- Compared with the tiny PowerPC target-info CMake entry, this parser component depends on a fuller MC/parser stack, reflecting its place deeper in the frontend-to-MC pipeline.
