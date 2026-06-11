## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`

This chunk is the later instrumentation logic for LLVM MemorySanitizer’s function visitor. It propagates MSan shadow/origin through target intrinsics, calls, returns, allocas, inline asm, selects, aggregate ops, and ABI-specific varargs lowering.

Important symbols and behavior:
- `maybeHandleX86SIMDIntrinsic()` handles many AVX512/AVX10/FP16/GFNI intrinsics by applying equivalent operations to shadow values or by generic masked-FP handlers.
- `maybeHandleArmSIMDIntrinsic()` handles AArch64 NEON shifts, pairwise ops, conversions, reductions, loads/stores, table ops, multiply/matrix/dot-product, and comparisons.
- `visitIntrinsicInst()` dispatches cross-platform, x86 SIMD, Arm SIMD, unknown intrinsic, then falls back to strict `visitInstruction()`.
- `visitCallBase()` is central call instrumentation:
  - special-cases inline asm;
  - special-cases `LibFunc_atomic_load` and `LibFunc_atomic_store`;
  - removes `memory` and `speculatable` function attributes before instrumentation;
  - propagates argument shadow through TLS unless eager `noundef` checks apply;
  - instruments variadic calls through `VAHelper`;
  - retrieves return shadow/origin from retval TLS unless `noundef` eager checks or `musttail` apply.
- `visitReturnInst()` stores return shadow/origin to retval TLS, or checks eagerly for `noundef`/`main`.
- `visitAllocaInst()` records allocas for later poisoning; `instrumentAlloca()`, `poisonAllocaUserspace()`, and `poisonAllocaKmsan()` implement stack poisoning paths.
- `handleSelectLikeInst()` models shadow for `select`: poisoned condition means result poison depends on both arm shadows and differing data bits; origins choose condition origin or selected-arm origin.
- `visitInstruction()` is the conservative fallback: check all sized operands, then mark result clean.

The vararg subsystem is a major ABI integration point:
- `VarArgHelperBase` provides TLS address helpers, `va_start`/`va_copy` list tracking, and `va_list` tag unpoisoning.
- ABI-specific helpers encode caller-side vararg shadows into `__msan_va_arg_tls`-style layouts, then copy them into target `va_list` save/overflow areas during `finalizeInstrumentation()`.
- Implementations visible here cover:
  - `VarArgAMD64Helper`
  - `VarArgAArch64Helper`
  - `VarArgPowerPC64Helper`
  - `VarArgPowerPC32Helper`
  - `VarArgSystemZHelper`
  - `VarArgI386Helper`
  - `VarArgGenericHelper` for ARM32, MIPS, RISCV, LoongArch64, Hexagon
  - `VarArgNoOpHelper`
- `CreateVarArgHelper()` selects helpers from `Triple`.
- `MemorySanitizer::sanitizeFunction()` skips MSan ctor and disabled functions, removes memory/speculatable attrs, creates `MemorySanitizerVisitor`, and runs function instrumentation.

Dependencies visible in this chunk:
- LLVM IR APIs: `IRBuilder`, `NextNodeIRBuilder`, `IntrinsicInst`, `CallBase`, `CallInst`, `InvokeInst`, `InlineAsm`, `DataLayout`, `Triple`, `AttributeMask`, `TargetLibraryInfo`, `LibFunc`.
- MSan pass state/runtime hooks: TLS pointers, shadow/origin helpers, runtime calls such as stack poisoning, origin setting, asm store instrumentation, retval/param/vararg TLS.
- Target ABI knowledge is embedded directly through constants and layout comments for AMD64, AArch64, PowerPC, SystemZ, i386, and generic targets.

Risks and limitations called out by the code:
- Several intrinsic handlers are approximate or incomplete:
  - AVX512 saturated down-converts are approximated with truncation.
  - Some 3-operand reciprocal/rndscale/scalef scalar variants are not handled.
  - AArch64 bfloat conversions are TODO.
  - Some min/max handlers note possible precision improvements.
- Vararg support is ABI-sensitive and approximate in places; comments note rough argument classification, frontend-lowered `va_arg` complications, and possible false positives on unsupported/no-op targets.
- `visitCallBase()` has conservative invoke handling where retval shadow may be marked clean if normal destination has multiple predecessors.
- Inline asm handling only covers visible constraints; hidden side effects are explicitly not modeled.
- SystemZ overflow handling notes it may not know real overflow size beyond `kParamTLSSize`.

Study notes:
- This file chunk is best read as MSan’s “edge handling” layer: it maps LLVM IR operations and target ABI conventions into shadow/origin propagation.
- Intrinsic handlers generally either apply the same intrinsic to shadow, OR input shadows, reduce shadows, or explicitly clean result shadow.
- Call/return instrumentation depends heavily on TLS conventions between caller and callee.
- Varargs are the most ABI-heavy part: each helper reconstructs where the frontend/lowering expects argument values and mirrors shadow bytes into corresponding memory.
