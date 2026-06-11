## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerEmscriptenEHSjLj.cpp`
- Purpose: `ModulePass` that lowers LLVM EH, `setjmp`, and `longjmp` into either Emscripten JS-glue conventions or Wasm EH/SjLj intrinsics, depending on `WebAssembly::WasmEnableEmEH`, `WasmEnableEmSjLj`, and `WasmEnableSjLj`.
- Important symbols/config: pass class `WebAssemblyLowerEmscriptenEHSjLj`; globals `__THREW__` / `__threwValue`; imports `getTempRet0`, `setTempRet0`, `__resumeException`, `llvm_eh_typeid_for`, `emscripten_longjmp`, `__wasm_setjmp`, `__wasm_setjmp_test`, `__wasm_longjmp`; CLI allowlist `emscripten-cxx-exceptions-allowed`; per-signature wrapper cache `InvokeWrappers`; catch finder cache `FindMatchingCatches`.
- Dependencies/integration: works at IR `Module`/`Function` level using `IRBuilder`, CFG splitting utilities, dominator info, SSA repair (`SSAUpdaterBulk`), Wasm EH helpers (`WasmEHInfo`), and target machine state for TLS globals/import marking. It assumes runtime support exists at link time and relies on later backend lowering for wasm intrinsics like `wasm.catch`.
- Behavior notes: `runEHOnFunction` converts `invoke` to imported `__invoke_*` wrappers, rewrites `landingpad`, `resume`, and `llvm.eh.typeid.for`; `runSjLjOnFunction` rewrites `setjmp`, replaces `longjmp`, splits blocks, inserts dispatch/catch paths, and calls `rebuildSSA` because CFG surgery breaks dominance.
- Risks/study notes: this pass encodes many ABI/runtime contracts in string names and magic values (`__THREW__ == 1` means exception, others mean longjmp). Unsupported/fragile cases are explicitly called out: indirect `setjmp`, `setjmp` inside funclets under Wasm EH, EM_ASM with SjLj, and several hacky EH/SjLj interactions such as treating `__cxa_end_catch` as longjmpable.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLowerRefTypesIntPtrConv.cpp`
- Purpose: `FunctionPass` that traps illegal `ptrtoint` / `inttoptr` conversions involving WebAssembly reference types.
- Important symbols/config: pass `WebAssemblyLowerRefTypesIntPtrConv`; type predicate `WebAssembly::isWebAssemblyReferenceType`; replacement trap is `llvm.debugtrap`.
- Dependencies/integration: scans IR instructions with `inst_iterator`; on a match, replaces uses with `PoisonValue`, inserts a `debugtrap`, and erases the original conversion.
- Risks/study notes: comments say uses become `null` or `0`, but implementation actually uses `poison`, so downstream consumers must tolerate poison semantics. The pass is intentionally conservative and turns questionable IR into an explicit trap rather than attempting legalization.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.cpp`
- Purpose: lowers WebAssembly `MachineInstr` into `MCInst`, including symbol references, type indices, function signatures, and final stack-form opcode selection.
- Important symbols/config: `WasmKeepRegisters` debug/test flag; `GetGlobalAddressSymbol`, `lowerSymbolOperand`, `lowerTypeIndexOperand`, `lowerEncodedFunctionSignature`, `removeRegisterOperands`.
- Dependencies/integration: uses `WebAssemblyAsmPrinter`, `WebAssemblyMachineFunctionInfo`, signature helpers from `WebAssemblyMachineFunctionInfo.cpp`, Wasm symbol metadata (`MCSymbolWasm`), and target flags like `MO_GOT`, `MO_TLS_BASE_REL`, `MO_CATCH_BLOCK_SIG`.
- Behavior notes: computes function/global symbol types lazily, synthesizes temporary symbols for type indices, decodes encoded signatures from `APInt`, and rewrites register-form opcodes to `_S` stack-form opcodes unless tests request register retention.
- Risks/study notes: several fatal paths enforce Wasm object constraints, e.g. no offsets on GOT/function/global/tag/table indices. This file is a key ABI boundary: wrong signature or symbol typing here will corrupt emitted Wasm metadata rather than just assembly text.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCInstLower.h`
- Purpose: declares the `WebAssemblyMCInstLower` helper used by asm printing to convert `MachineInstr` to `MCInst`.
- Important symbols/config: owns `MCContext &Ctx` and `WebAssemblyAsmPrinter &Printer`; private helpers for symbol lowering and type-index/signature lowering; public entrypoint `lower`.
- Dependencies/integration: interface depends on Wasm binary types (`wasm::ValType`), `MachineInstr`, `MachineOperand`, and `MCInst`.
- Risks/study notes: the header exposes only lowering APIs; signature/type-index creation details are intentionally encapsulated in the `.cpp`, so callers rely on it to preserve Wasm symbol/signature invariants.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMCLowerPrePass.cpp`
- Purpose: `ModulePass` that pre-collects symbol-use information needed by MC lowering / asm printing before emission begins.
- Important symbols/config: pass `WebAssemblyMCLowerPrePass`; writes into `MachineModuleInfoWasm::MachineSymbolsUsed`.
- Dependencies/integration: requires `MachineModuleInfoWrapperPass`; iterates each `MachineFunction`, skipping debug and inline asm, then records symbol operands used by machine instructions.
- Risks/study notes: it preserves CFG and acts as a staging pass for `emitExternalDecls` in the Wasm asm printer. If it misses a symbol kind, external declaration emission can become incomplete even though codegen succeeds.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.cpp`
- Purpose: implements WebAssembly-specific per-`MachineFunction` state plus shared helpers for signature/legal-value computation.
- Important symbols/config: `WebAssemblyFunctionInfo::~WebAssemblyFunctionInfo`, `clone`, `initWARegs`; helper APIs `computeLegalValueVTs`, `computeSignatureVTs`, `valTypesFromMVTs`, `signatureFromMVTs`; YAML serialization hooks.
- Dependencies/integration: uses `WebAssemblyTargetLowering`, `WebAssemblySubtarget`, `WebAssemblyUtilities`, and `ComputeValueVTs` to translate LLVM IR types into legal machine value types and Wasm signatures.
- Behavior notes: `computeSignatureVTs` handles multivalue fallback to hidden sret-style pointer params, varargs pointer slots, and Swift calling-convention extras (`swiftself`, `swifterror`, `swiftasync`) so indirect-call signatures match caller/callee.
- Risks/study notes: signature computation is central to indirect calls, imports, and MC symbol typing. Bugs here likely manifest as signature mismatches rather than local instruction failures.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.h`
- Purpose: declares `WebAssemblyFunctionInfo`, the core mutable per-function backend state for params/results/locals, stackification, local numbering, and frame-base bookkeeping.
- Important symbols/config: vectors `Params`, `Results`, `Locals`, `WARegs`; `BitVector VRegStackified`; vregs for varargs/base/frame; `CFGStackified`; accessors/mutators for all of them; helper declarations matching the `.cpp`.
- Dependencies/integration: consumed by many later passes (`RegStackify`, `RegNumbering`, `ReplacePhysRegs`, `MCInstLower`) as the shared source of Wasm-local/register metadata.
- Risks/study notes: several getters assert that fields were initialized (`VarargVreg`, `FrameBaseVreg`, `FrameBaseLocal`), so pass ordering matters. The class mixes semantic ABI data (params/results) with late-lowering artifacts (WA regs, stackified state), which is convenient but tightly couples pipeline stages.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMemIntrinsicResults.cpp`
- Purpose: machine-level optimization that exploits the fact that libcalls for `memcpy`/`memmove`/`memset` return their destination pointer.
- Important symbols/config: pass `WebAssemblyMemIntrinsicResults`; helper `replaceDominatedUses`; libcall names resolved through `LibcallLoweringInfoWrapper` and `TargetLibraryInfo`.
- Dependencies/integration: requires `LiveIntervals`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, libcall-lowering metadata, and liveness tracking. It runs on `WebAssembly::CALL` machine ops after lowering to libcalls.
- Behavior notes: rewrites dominated uses of the input destination register to the call result register, extends/shrinks live intervals, and marks kills/deadness accordingly to improve later stackification/local traffic.
- Risks/study notes: correctness depends on signature matching (`from/to` same reg class) and accurate live interval VN reasoning. This is a target-specific analogue of “returned” optimization because LLVM memory intrinsics themselves return `void`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyNullifyDebugValueLists.cpp`
- Purpose: temporary machine pass that degrades `DBG_VALUE_LIST` instructions to undefined debug values because the backend cannot represent them correctly yet.
- Important symbols/config: pass `WebAssemblyNullifyDebugValueLists`; checks `TargetOpcode::DBG_VALUE_LIST`; uses `MI.setDebugValueUndef()`.
- Dependencies/integration: sits in debug-info pipeline before `WebAssemblyDebugValueManager` would otherwise mishandle list-valued debug locations.
- Risks/study notes: deliberately loses debug precision, causing values to appear “optimized out”. This is a stopgap tied to LLVM issue `#49705`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeLiveIntervals.cpp`
- Purpose: cleans up `LiveIntervals` for post-RA style WebAssembly passes by separating unrelated value-number components into distinct intervals.
- Important symbols/config: pass `WebAssemblyOptimizeLiveIntervals`; calls `LIS.splitSeparateComponents`; updates `WebAssemblyFunctionInfo::FrameBaseVreg`; removes dead `IMPLICIT_DEF`s from function entry.
- Dependencies/integration: requires tracked liveness and `LiveIntervals`; preserves CFG and most other analyses; expects to run after transformations that create multi-def, non-SSA-ish vregs.
- Risks/study notes: frame-base debug tracking is lossy when splits occur; the pass keeps only the last split frame-base vreg. Dead `IMPLICIT_DEF` cleanup is coupled to an earlier irreducible-control-flow workaround.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyOptimizeReturned.cpp`
- Purpose: IR `FunctionPass` that propagates call results back into dominated uses of parameters marked with the `returned` attribute.
- Important symbols/config: class `OptimizeReturned`; visitor method `visitCallBase`; requires `DominatorTree`.
- Dependencies/integration: works before machine lowering, complementing target-specific local traffic reductions. It ignores constants and lifetime markers.
- Risks/study notes: always returns `true` from `runOnFunction`, even if no replacement occurred, so it may over-report modification. Semantics depend on precise dominance over `Use`, not just instruction order.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyPeephole.cpp`
- Purpose: late machine peephole pass for a few WebAssembly-specific cleanups.
- Important symbols/config: CLI flag `disable-wasm-fallthrough-return-opt`; helpers `maybeRewriteToDrop` and `maybeRewriteToFallthrough`.
- Dependencies/integration: uses `WebAssemblyFunctionInfo` stackification state, `MachineRegisterInfo`, `TargetLibraryInfo`, and libcall-lowering data to recognize memory-intrinsic libcalls.
- Behavior notes: if a memory-intrinsic call result equals the input destination register, it rewrites the def to a fresh dead stackified “drop” reg; it also converts a terminal `RETURN` in the final block into `FALLTHROUGH_RETURN`, inserting copies so operands are stackified.
- Risks/study notes: signature assumptions are strict and fatal on mismatch. The fallthrough-return optimization is last-block sensitive and gated by a flag, suggesting test fragility or debugger sensitivity.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReduceToAnyAllTrue.cpp`
- Purpose: IR `FunctionPass` that canonicalizes certain vector reductions into Wasm SIMD `anytrue` / `alltrue` intrinsics.
- Important symbols/config: pass `WebAssemblyReduceToAnyAllTrue`; caches whether a module contains `vector_reduce_or` / `vector_reduce_and`; matches with `PatternMatch`.
- Dependencies/integration: requires `SIMD128` support from `WebAssemblySubtarget`; emits `Intrinsic::wasm_anytrue` or `Intrinsic::wasm_alltrue`.
- Behavior notes: rewrites `reduce.or(X) != 0` to `anytrue(X) != 0` and `reduce.and(zext(icmp ne X, 0)) != 0` to `alltrue(X) != 0`, then deletes now-dead original intrinsics.
- Risks/study notes: matching is intentionally narrow; only one-use reduce intrinsics are transformed. The module-level cache avoids rescanning but depends on module pointer identity, not invalidation.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRefTypeMem2Local.cpp`
- Purpose: IR pass that moves allocas of Wasm reference types into local address space so they can lower to `local.get`/`local.set` instead of memory traffic.
- Important symbols/config: pass `WebAssemblyRefTypeMem2Local`; checks `+reference-types` target feature; creates new alloca in `WebAssembly::WASM_ADDRESS_SPACE_VAR`.
- Dependencies/integration: uses `InstVisitor`, `IRBuilder`, and manual RAUW-like replacement because address space changes make ordinary `replaceAllUsesWith` invalid.
- Risks/study notes: only `AllocaInst` is handled; other memory forms are untouched. Correctness relies on all uses tolerating the addrspace change, so this is an aggressive but localized preparation pass.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegColoring.cpp`
- Purpose: machine pass that “colors” virtual registers to reduce the total number of Wasm locals by coalescing non-overlapping live intervals.
- Important symbols/config: pass `WebAssemblyRegColoring`; helpers `computeWeight`, `buildVRegToDbgValueMap`, `undefInvalidDbgValues`.
- Dependencies/integration: needs `LiveIntervals` and `MachineBlockFrequencyInfo`; consults `WebAssemblyFunctionInfo` to skip stackified regs and update frame-base vreg if coalesced.
- Behavior notes: sorts intervals by live-in priority, spill weight, and position; assigns them to reusable colors when reg class and overlap constraints permit; then rewrites operands via `MRI.replaceRegWith`.
- Risks/study notes: skips functions with `exposesReturnsTwice()` to avoid setjmp/longjmp miscompiles. Debug-value handling is a major complexity: coalescing can silently change variable meaning unless conflicting `DBG_VALUE`s are explicitly undefed.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegNumbering.cpp`
- Purpose: assigns final WebAssembly local/register numbers (`WAReg`) to virtual registers.
- Important symbols/config: pass `WebAssemblyRegNumbering`; uses `WebAssemblyFunctionInfo::initWARegs`, `setWAReg`, `getParams`, `isVRegStackified`; stackified regs are encoded as `INT32_MIN | index`.
- Dependencies/integration: consumes entry `ARGUMENT_*` pseudo-instructions for live-in numbering, then numbers remaining used vregs after parameter slots. Later MC lowering queries this numbering.
- Risks/study notes: numbering policy is simple first-use order, not frequency-optimized. Stackified “registers” are not real locals; the negative encoding is a private contract with later emission logic.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegStackify.cpp`
- Purpose: major late machine optimization that rewrites eligible vreg dataflow into LIFO expression-stack form, enabling stack-machine code generation with fewer locals.
- Important symbols/config: pass `WebAssemblyRegStackify`; helpers `imposeStackOrdering`, `query/queryCallee`, `getVRegDef`, `hasSingleUse`, `isSafeToMove`, `moveForSingleUse`, `rematerializeCheapDef`, `moveAndTeeForMultiUse`; internal traversal utilities `TreeWalkerState` and `CommutingState`.
- Dependencies/integration: consumes `WebAssemblyFunctionInfo` stackified state, optional `LiveIntervals` and `MachineDominatorTree` when optimizing, and `WebAssemblyDebugValueManager` to move/clone debug users while sinking defs.
- Behavior notes: walks blocks bottom-up, tries to move defs to uses, rematerialize cheap defs, or insert `TEE_*` for profitable multi-use cases; marks stackified vregs and adds implicit `VALUE_STACK` uses/defs to enforce ordering.
- Risks/study notes: correctness is heavily tied to memory/side-effect motion checks, special handling for trapping ops, multivalue defs, frame-base debug state, and inline asm exclusions. This pass is central to Wasm’s stack-machine lowering model and one of the more intricate backend stages.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterBanks.td`
- Purpose: TableGen declaration of GISel register banks for WebAssembly scalar, vector, and reference types.
- Important symbols/config: banks `I32RegBank`, `I64RegBank`, `F32RegBank`, `F64RegBank`, `V128RegBank`, `EXTERNREFRegBank`, `FUNCREFRegBank`, `EXNREFRegBank`.
- Dependencies/integration: paired with register classes and `WebAssemblyRegisterInfo::getConstrainedRegClassForOperand`; used by GlobalISel register-bank selection.
- Risks/study notes: intentionally minimal; each bank maps one Wasm value family. Any new Wasm value type needs synchronized updates here and in register-class mapping code.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.cpp`
- Purpose: target register-info implementation covering reserved regs, frame-index elimination, frame-register selection, pointer reg class, and reg-bank-to-reg-class constraints.
- Important symbols/config: reserves `SP32/SP64/FP32/FP64`; `eliminateFrameIndex`; `getFrameRegister`; `getPointerRegClass`; `getConstrainedRegClassForOperand`.
- Dependencies/integration: uses `WebAssemblyFrameLowering`, `WebAssemblyMachineFunctionInfo`, `MachineFrameInfo`, `MachineInstrBuilder`, and register-bank info from GISel.
- Behavior notes: folds frame offsets directly into load/store offsets or adjacent constants when possible; otherwise synthesizes explicit const+add instructions. `getFrameRegister` prefers virtualized frame base if `ReplacePhysRegs` already ran.
- Risks/study notes: several optimizations assume non-negative offsets and constant forms. Bank-to-class mapping must stay aligned with `.td` bank definitions and generated register classes.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.h`
- Purpose: declares `WebAssemblyRegisterInfo`, the target-specific `TargetRegisterInfo` subclass.
- Important symbols/config: overrides for callee-saved regs, reserved regs, frame-index elimination, frame-register query, pointer reg class, no-preserved mask, and constrained reg-class lookup.
- Dependencies/integration: includes generated register-info header and is consumed broadly by machine passes and instruction info.
- Risks/study notes: interface is thin; most interesting target behavior lives in the `.cpp`. Returning `nullptr` from `getNoPreservedMask` documents that this target does not use that mechanism.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.td`
- Purpose: TableGen source defining nominal physical registers and register classes for the WebAssembly backend.
- Important symbols/config: special regs `FP32/FP64/SP32/SP64`, pseudo regs `VALUE_STACK` and `ARGUMENTS`, nominal typed regs like `I32_0`, and classes `I32`, `I64`, `F32`, `F64`, `V128`, `FUNCREF`, `EXTERNREF`, `EXNREF`.
- Dependencies/integration: feeds generated register-info code, interacts with stackification (`VALUE_STACK`) and live-in argument ordering (`ARGUMENTS`).
- Risks/study notes: despite WebAssembly lacking a real hardware register file, LLVM still needs physical-register-like descriptors. The pseudo regs are semantic ordering devices, not machine resources.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReplacePhysRegs.cpp`
- Purpose: replaces remaining explicit physical-register uses with fresh virtual registers once LLVM no longer requires true physical identities.
- Important symbols/config: pass `WebAssemblyReplacePhysRegs`; skips pseudo regs `VALUE_STACK` and `ARGUMENTS`; if replacing the frame register, records the new vreg in `WebAssemblyFunctionInfo`.
- Dependencies/integration: must run before `LiveIntervals` become active; it converts SP/FP-style backend artifacts into ordinary vregs so later coloring/stackification can handle them uniformly.
- Risks/study notes: only explicit operands are rewritten. Pass ordering is critical because later analyses assume the vregized frame base is already installed if needed.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.cpp`
- Purpose: central table translating LLVM runtime libcalls into Wasm function signatures.
- Important symbols/config: large enum `RuntimeLibcallSignature`; table builder `RuntimeLibcallSignatureTable`; name map `StaticLibcallNameMap`; exported helpers `WebAssembly::getLibcallSignature(Subtarget, RTLIB::Libcall/StringRef, ...)`.
- Dependencies/integration: depends on `WebAssemblySubtarget` for pointer width and multivalue-return capability. Used wherever external libcall symbols need Wasm signatures, especially indirect symbol/type emission.
- Behavior notes: encodes signatures for arithmetic, FP, conversion, memory, stack protector, and return-address libcalls; many atomic-related entries are explicitly `unsupported`; multivalue-capable targets return multiple values directly, otherwise prepend a pointer param for out-results.
- Risks/study notes: this file is ABI-defining and easy to drift from actual runtime implementations. It also assumes libcall-name uniqueness per triple and notes a FIXME about mixed triples/libcall variants.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRuntimeLibcallSignatures.h`
- Purpose: declares the Wasm libcall-signature query APIs.
- Important symbols/config: two overloads of `getLibcallSignature`, by `RTLIB::Libcall` and by symbol `StringRef`.
- Dependencies/integration: shared header for code that needs Wasm return/param `ValType` vectors for runtime calls.
- Risks/study notes: callers must pass empty output vectors; the implementation asserts that and may `llvm_unreachable` on unsupported or unknown names.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.cpp`
- Purpose: target `SelectionDAG` hook implementation, mainly specializing bulk-memory lowering for memcpy/memmove/memset.
- Important symbols/config: target nodes `WebAssemblyISD::CALL` / `RET_CALL`; `EmitTargetCodeForMemcpy`, `EmitTargetCodeForMemmove`, `EmitTargetCodeForMemset`.
- Dependencies/integration: consults `WebAssemblySubtarget::hasBulkMemoryOpt()` and address-width to decide whether to emit target-specific DAG nodes using memory index `0` and `i32`/`i64` lengths.
- Behavior notes: uses custom `MEMCPY`/`MEMSET` target nodes instead of raw Wasm `memory.copy` / `memory.fill` because LLVM IR expects zero-length operations not to trap on invalid pointers.
- Risks/study notes: the zero-length semantic adjustment is the key subtlety here. If bulk-memory support is absent, the hooks return empty `SDValue` and generic lowering must handle the intrinsic.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.h`
- Purpose: declares `WebAssemblySelectionDAGInfo` and the small `WebAssemblyISD::NodeType` enum extension.
- Important symbols/config: enum values `CALL`, `RET_CALL`; overrides for target-node naming and memcpy/memmove/memset DAG emission hooks.
- Dependencies/integration: ties generated SDNode info to target-specific SelectionDAG lowering.
- Risks/study notes: small surface area, but it defines the target-node namespace boundary that the `.cpp` and generated code must agree on.
