## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Arm64ECCallLowering.cpp`
- **Purpose:** IR `ModulePass` that rewrites Arm64EC external/indirect calls so cross-architecture calls go through runtime helpers and synthesized thunks; it also absorbs Control Flow Guard handling.
- **Key symbols/config:** hidden flags `arm64ec-lower-direct-to-indirect` and `arm64ec-generate-thunks`; `ThunkArgTranslation`, `ThunkArgInfo`; thunk builders `buildExitThunk`, `buildEntryThunk`, `buildGuestExitThunk`, `buildPatchableThunk`; call rewriter `lowerCall`; module driver `runOnModule`.
- **ABI/config logic:** `getThunkType`, `getThunkRetType`, `getThunkArgTypes`, and `canonicalizeThunkType` derive paired Arm64/X64 signatures, encode thunk names, special-case `sret+inreg`, variadics, small FP/integer/aggregate cases, and decide direct vs bitcast vs pointer-indirect translation.
- **Dependencies/integration:** uses LLVM IR APIs, COFF support, Arm64EC mangling (`getArm64ECMangledFunctionName`), calling convention enums, and runtime globals such as `__os_arm64x_check_icall_cfg`, `__os_arm64x_check_icall`, `__os_arm64x_dispatch_call`, `__os_arm64x_dispatch_call_no_redirect`. It emits metadata (`arm64ec_unmangled_name`, `arm64ec_ecmangled_name`, `arm64ec_exp_name`, `arm64ec_hasguestexit`) and the `llvm.arm64ec.symbolmap` global for later object emission/linking.
- **Risks:** several `FIXME`s and disabled `#if 0` paths mean argument-size/alignment-aware canonicalization is incomplete; variadic thunk lowering admits incomplete x64 handling; direct-call detection misses bitcasted callees; aggregate canonicalization is subtle and can miscompile unusual struct/array cases.
- **Study notes:** trace `processFunction` first, then compare entry/exit/guest-exit thunk construction. The hybrid patchable path is separate and alias-heavy; symbol renaming/comdat adjustments are core to understanding later Arm64EC asm emission.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64AsmPrinter.cpp`
- **Purpose:** final AArch64 machine-code printer from `MachineInstr` to `MCInst`/assembler directives, with a large amount of manual lowering for pseudos, metadata sections, security features, and ABI-specific fixups.
- **Key symbols/config:** class `AArch64AsmPrinter`; CLI flag `aarch64-ptrauth-auth-checks`; state such as `SectionToImportedFunctionCalls`, `HwasanMemaccessSymbols`, `ShouldEmitWeakSwiftAsyncExtendedFramePointerFlags`; central dispatcher `emitInstruction`; major helpers `emitStartOfAsmFile`, `emitEndOfAsmFile`, `emitFunctionEntryLabel`, `emitAttributes`, `recordIfImportCall`.
- **Feature areas visible here:** Arm64EC alias emission; XRay sled emission; KCFI checks; HWASan stub synthesis; jump-table lowering; MOPS pseudo expansion; stackmap/patchpoint/statepoint/fault map emission; Windows SEH directives; pointer-auth sign/auth/branch/check sequences; TLS descriptor call sequences; Mach-O IFUNC stub/helper emission.
- **Dependencies/integration:** sits on top of `AsmPrinter`, `MCStreamer`, `AArch64MCInstLower`, `AArch64TargetStreamer`, object-format-specific `MachineModuleInfo*`, `AArch64Subtarget`, `AArch64FunctionInfo`, and IR constants like `ConstantPtrAuth`. It consumes metadata/module flags from earlier passes and emits object-format sections, relocations, aliases, and notes.
- **Risks:** this file is heavily platform- and subtarget-conditional, with many `assert`/`report_fatal_error` paths for unsupported combinations; pointer-auth behavior varies by FPAC, deactivation symbols, and CLI override; helper routines temporarily replace `STI` in some emission paths; import-call optimization depends on precise COFF bookkeeping.
- **Study notes:** start from `emitInstruction` as the dispatch map, then follow the specialized lowerers by topic. For current repository subset A, Arm64EC-related alias emission here complements `AArch64Arm64ECCallLowering.cpp`.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64BranchTargets.cpp`
- **Purpose:** machine-function hardening pass that inserts BTI landing pads at function entries and basic blocks that may be reached by indirect call/jump when Branch Target Identification is enabled.
- **Key symbols/config:** `AArch64BranchTargetsImpl::run`, `addBTI`; legacy/new PM wrappers; local BTI encoding constants `BTIBase`, `BTIC`, `BTIJ`, `BTIMask`.
- **Dependencies/integration:** depends on `AArch64FunctionInfo::branchTargetEnforcement()`, `AArch64Subtarget`, `MachineJumpTableInfo`, EH/WinCFI block properties, and `getBTIHintNum`. It runs in machine codegen before asm emission.
- **Heuristics:** function entry gets `CouldCall` when externally reachable or, on non-ELF, conservatively due to possible long-branch thunks; address-taken blocks and jump-table targets get `CouldJump`; EH pads may be treated as call or jump targets depending on WinCFI state.
- **Risks:** correctness relies on linker/runtime assumptions differing between ELF and non-ELF; insertion point skips EH labels, meta/CFI, and `EMITBKEY`; `PACIASP`/`PACIBSP` suppress BTI only for pure `BTI c`, not `BTI jc`.
- **Study notes:** focus on the `CouldCall`/`CouldJump` classification and the exact insertion point logic, especially the WinEH `.seh_nop` case.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.cpp`
- **Purpose:** custom calling-convention helpers used by the generated AArch64 CC tables, mainly for consecutive-register aggregate blocks and Darwin vararg stack layout.
- **Key symbols/config:** register lists `XRegList`, `HRegList`, `SRegList`, `DRegList`, `QRegList`, `ZRegList`, `PRegList`; helpers `finishStackBlock`, `CC_AArch64_Custom_Stack_Block`, `CC_AArch64_Custom_Block`; generated rules are pulled in via `AArch64GenCallingConv.inc`.
- **Dependencies/integration:** uses `CCState`, `CCValAssign`, `AArch64Subtarget`, `AArch64TargetLowering`, and `DataLayout`; these helpers are invoked from TableGen-generated CC handlers declared in the `.td` file.
- **Behavior highlights:** tries to allocate contiguous register blocks for `[N x Ty]`-style broken-down members; if that fails, spills the whole block with ABI-specific slot alignment; scalable vector tuples get special handling by temporarily reserving all Z/P regs and reinvoking the generated assigner to force indirect passing.
- **Risks:** the scalable-vector fallback is delicate because it mutates `ArgFlags` and register allocation state to avoid recursive re-entry; Darwin ILP32 packing of `[N x i32]` into X registers uses `ZExt`/`AExtUpper` conventions that are easy to misread.
- **Study notes:** read this together with the `CCIfConsecutiveRegs<CCCustom<...>>` hooks in `AArch64CallingConvention.td`; this file explains the cases TableGen alone cannot express.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.h`
- **Purpose:** declaration surface for AArch64 calling-convention entry points used by codegen and the generated calling-convention tables.
- **Key symbols/config:** exported analyzers for AAPCS, Darwin, Win64, Arm64EC vararg/thunk/CFGuard, GHC, Preserve-None, plus return-path analyzers like `RetCC_AArch64_AAPCS`, `RetCC_AArch64_Arm64EC_Thunk`, and `RetCC_AArch64_Arm64EC_CFGuard_Check`.
- **Dependencies/integration:** includes `llvm/CodeGen/CallingConvLower.h`; function signatures match the standard LLVM `CCAssignFn` shape and must stay synchronized with generated and manually implemented handlers.
- **Integration role:** this header is the stable ABI boundary between TableGen-generated CC code, custom C++ helpers, and target lowering code that selects a calling-convention entry point.
- **Risks:** declarations only, but signature drift would break generation or dispatch silently at compile time; Arm64EC-related entry points are numerous and easy to mismatch.
- **Study notes:** useful as a compact map of supported AArch64 ABI variants before diving into the `.td` rules.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CallingConvention.td`
- **Purpose:** primary declarative source for AArch64 calling-convention rules and callee-saved-register sets, later compiled into generated C++ logic.
- **Key symbols/config:** helper predicates `CCIfBigEndian`, `CCIfILP32`, `CCIfSubtarget`; shared rule block `AArch64_Common`; calling-convention defs including `CC_AArch64_AAPCS`, `RetCC_AArch64_AAPCS`, `CC_AArch64_Win64PCS`, `CC_AArch64_Arm64EC_VarArg`, `CC_AArch64_Arm64EC_Thunk`, `CC_AArch64_Arm64EC_Thunk_Native`, Darwin PCS variants, `CC_AArch64_GHC`, and `CC_AArch64_Preserve_None`.
- **Arm64EC specifics visible here:** dedicated vararg ABI, thunk ABI matching x64 register/stack layout with Arm64 register names, `CFGuardTarget` register assignments, Arm64EC return-register mapping, and custom callee-save set `CSR_Win_AArch64_Arm64EC_Thunk`.
- **Dependencies/integration:** references custom C++ callbacks `CC_AArch64_Custom_Block` and `CC_AArch64_Custom_Stack_Block`, plus `AArch64Subtarget` predicates. The many `CSR_*` definitions feed regmask/callee-save generation across normal, Darwin, Windows, SVE/SME, TLS, runtime, and shadow-call-stack variants.
- **Risks:** rule order is semantic; earlier matches shadow later ones. Split-`i128`, byval, `sret`/`inreg`, vector-shadow-register rules, and Preserve-None register ordering are subtle and easy to break. CSR ordering also matters for frame layout, as comments note.
- **Study notes:** start with `AArch64_Common`, then compare the Win64, Arm64EC, and Darwin deltas. The CSR section is as important as the CC section because frame lowering depends on it.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64CleanupLocalDynamicTLSPass.cpp`
- **Purpose:** machine-function optimization that deduplicates repeated local-dynamic TLS module-base lookups inside dominance regions.
- **Key symbols/config:** pass `LDTLSCleanup`; `runOnMachineFunction`; recursive dominator walk `VisitNode`; helpers `replaceTLSBaseAddrCall` and `setRegister`.
- **Trigger conditions:** only runs when the function is not skipped and `AArch64FunctionInfo::getNumLocalDynamicTLSAccesses()` reports at least two accesses; it targets `AArch64::TLSDESC_CALLSEQ` whose symbol operand is exactly `"_TLS_MODULE_BASE_"`.
- **Dependencies/integration:** uses `MachineDominatorTree`, `MachineRegisterInfo`, `TargetOpcode::COPY`, and the convention that the TLS base address result is in `X0`. It runs after TLS lowering has materialized local-dynamic call sequences.
- **Risks:** matching is intentionally narrow and opcode/symbol-specific; correctness depends on SSA dominance and the assumption that later users can consume a copied `X0` result; erasing the original call must also erase additional call info when present.
- **Study notes:** simple pass with high leverage: first qualifying call is followed by a copy into a new vreg, later dominated calls are replaced by copies from that vreg back into `X0`.
