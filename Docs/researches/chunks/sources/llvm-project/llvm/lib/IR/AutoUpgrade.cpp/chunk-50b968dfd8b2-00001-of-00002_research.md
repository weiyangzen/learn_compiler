## `sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`

**Purpose:** Implements LLVM IR auto-upgrade logic for deprecated intrinsics, metadata formats, global variables, debug info, NVVM annotations, ARC runtime markers, bitcast behavior, and target-specific ABI/signature changes. This chunk covers declaration detection/upgrading, call rewriting, global ctor/dtor upgrade, TBAA upgrade, debug-info stripping/record conversion, NVVM metadata migration, and part of ARC runtime upgrading.

**Important symbols/configuration:**
- `DisableAutoUpgradeDebugInfo`: command-line opt disabling debug-info auto-upgrade.
- `UpgradeIntrinsicFunction`, `UpgradeIntrinsicCall`, `UpgradeCallsToIntrinsic`: central intrinsic declaration/call upgrade pipeline.
- `upgradeIntrinsicFunction1`: dispatches by intrinsic name prefix after `llvm.` and decides whether an intrinsic needs remangling, replacement declaration, or call-level expansion.
- Target-specific declaration helpers:
  - X86: `shouldUpgradeX86Intrinsic`, `upgradeX86IntrinsicFunction`, BF16/mask/signature helpers.
  - ARM/AArch64: `upgradeArmOrAarch64IntrinsicFunction`.
  - NVPTX/NVVM: `shouldUpgradeNVPTX*`, BF16/shared-cluster/TMA helpers.
  - RISCV, AMDGCN, Wasm handled inside `upgradeIntrinsicFunction1`.
- Target-specific call expansion helpers:
  - `upgradeX86IntrinsicCall`, `upgradeNVVMIntrinsicCall`, `upgradeAArch64IntrinsicCall`, `upgradeARMIntrinsicCall`, `upgradeAMDGCNIntrinsicCall`.
- Debug migration:
  - `upgradeDbgIntrinsicToDbgRecord`, `unwrapMAVOp`, `unwrapMAVMetadataOp`.
  - Converts old `llvm.dbg.*` calls into `DbgRecord` forms when enabled.
- Metadata/global upgrades:
  - `UpgradeGlobalVariable`: converts old `llvm.global_ctors/dtors` 2-field entries to 3-field entries with null data pointer.
  - `UpgradeTBAANode`: converts scalar TBAA nodes/tags to struct-path-aware format.
  - `UpgradeDebugInfo`: verifies current debug metadata or strips invalid/outdated debug info.
  - `UpgradeNVVMAnnotations`: converts old `nvvm.annotations` metadata into function attributes.
- Pointer/address-space compatibility:
  - `UpgradeBitCastInst`, `UpgradeBitCastExpr`: replace invalid pointer-address-space bitcasts with `ptrtoint`/`inttoptr` through `i64`.
- ARC:
  - `UpgradeInlineAsmString` and `upgradeRetainReleaseMarker` update Objective-C ARC marker syntax from `# marker` style to `; marker`.

**Dependencies:**
- Heavy LLVM IR infrastructure: `Function`, `Module`, `CallBase`, `IRBuilder`, `Intrinsic`, `Constants`, `Attributes`, `Metadata`, `DebugInfoMetadata`, `Verifier`.
- Target intrinsic headers: X86, ARM, AArch64, AMDGPU, NVPTX, RISCV, WebAssembly.
- Target address-space/constants: `AMDGPUAddrSpace.h`, `NVPTXAddrSpace.h`, `NVVMAttributes.h`.
- Utility dependencies: `StringRef`, `StringSwitch`, `Regex`, `MDBuilder`, `TimeProfiler`, `Triple`.
- Uses generated/central intrinsic APIs such as `Intrinsic::getOrInsertDeclaration`, `Intrinsic::remangleIntrinsicFunction`, `Intrinsic::getAttributes`, and `Intrinsic::isSignatureValid`.

**Integration role:**
- Sits at the compatibility boundary for loading old LLVM IR/bitcode into newer LLVM.
- Declaration upgrade first identifies obsolete intrinsic signatures/names and optionally returns a replacement `Function`.
- Call upgrade then rewrites old call sites into new intrinsic calls or equivalent canonical IR instructions.
- Some upgrades intentionally set `NewFn = nullptr`; those require call expansion rather than direct declaration replacement.
- After upgrading, intrinsic attributes are refreshed when the resulting signature is valid.
- Also upgrades module-level constructs that affect ABI/codegen behavior, especially NVVM annotations and global ctor/dtor layouts.

**Risks and sharp edges:**
- Many upgrade paths rely on exact intrinsic name string prefixes and positional operands; typo or signature drift can silently miss an upgrade or hit `llvm_unreachable`.
- Some helpers assume constants for immediates/masks and call `cast<ConstantInt>` directly.
- Several target call upgrades emit fatal errors on unexpected vector widths, suffixes, or malformed signatures.
- Debug upgrade intentionally tolerates malformed metadata until verifier handling, but invalid debug info may be stripped.
- Address-space bitcast upgrade assumes max pointer size of 64 bits because no target data layout is available.
- NVVM annotation migration mutates metadata into attributes and removes upgraded key/value pairs; consumers must understand both old and new forms during transition.
- There is a visible debug print in AArch64 `neon.bfcvtn` handling: `dbgs() << "Trunc: " << *Trunc << "\n";`, which may be accidental diagnostic noise.

**Study notes:**
- The file is best read as two phases: “does this declaration need upgrade?” and “how do old call operands map to new IR?”
- `NewFn == nullptr` is meaningful: it signals that the old intrinsic should be replaced by custom IR or removed.
- X86 dominates the chunk, especially AVX512 mask upgrades, where old target intrinsics are lowered to canonical vector ops plus `select`.
- NVVM handling mixes direct LLVM intrinsic replacements, address-space corrections, BF16 type fixes, atomics, barriers, and metadata-to-attribute migration.
- ARM/AArch64 upgrades focus on renamed intrinsics, predicate-width fixes, BF16 type changes, and SVE tuple/load conversions.
- AMDGCN upgrades canonicalize old atomic intrinsics to `atomicrmw` and repair WMMA argument/signature changes.
- The code prefers preserving call metadata, names, tail-call kind, operand bundles, and attributes where replacement calls are constructed manually.
