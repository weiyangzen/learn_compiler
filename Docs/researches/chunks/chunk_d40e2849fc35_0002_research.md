# Chunk Research: chunk_d40e2849fc35_0002

Source path: `sources/valgrind/VEX/priv/host_ppc_isel.c`
Line range: 6805-7427

## Scope

This chunk covers the tail of the PowerPC VEX instruction selector. It starts in the middle of the `Ist_WrTmp` statement selector case, continues through `Ist_LLSC`, `Ist_Dirty`, memory fence, no-op marker, and `Ist_Exit` handling, then defines `iselNext()` for basic-block terminators and the public top-level selector `iselSB_PPC()`.

The chunk is executable selector logic. It does not define new public data structures, but it builds `PPCInstr` objects, allocates virtual host registers for IR temporaries, and returns the final `HInstrArray` for a translated superblock.

## APIs And Entry Points

- `iselStmt(ISelEnv* env, IRStmt* stmt, IREndness IEndianess)` is already open before this chunk. The visible part handles temporary writes for non-scalar and special types, load-linked/store-conditional statements, dirty helper calls, memory barriers, instruction markers, ABI hints, no-ops, and conditional exits. Unsupported statement forms fall through to `stmt_fail`, print the IR statement with `ppIRStmt()`, and panic with `vpanic("iselStmt(ppc)")`.
- `static void iselNext(ISelEnv* env, IRExpr* next, IRJumpKind jk, Int offsIP, IREndness IEndianess)` selects the basic-block final transfer. It emits direct, indirect, or assisted control-transfer pseudo-instructions depending on whether the destination is constant, the jump kind, and `env->chainingAllowed`.
- `HInstrArray* iselSB_PPC(const IRSB* bb, VexArch arch_host, const VexArchInfo* archinfo_host, const VexAbiInfo* vbi, Int offs_Host_EvC_Counter, Int offs_Host_EvC_FailAddr, Bool chainingAllowed, Bool addProfInc, Addr max_ga)` is the exported per-block selector entry point. It validates PPC32/PPC64 host mode and host capability masks, initializes `ISelEnv`, allocates the IR temporary to virtual register map, emits the leading event check and optional profile increment, selects all statements, selects the final `next`, records `n_vregs`, and returns the generated instruction array.

The chunk depends heavily on selector helpers defined earlier in the file: `lookupIRTemp()`, `lookupIRTempPair()`, `lookupIRTempQuad()`, `newVRegI()`, `mk_iMOVds_RR()`, `iselWordExpr_R()`, `iselInt128Expr_to_32x4()`, `iselCondCode()`, `iselDblExpr()`, `iselFltExpr()`, `iselDfp32Expr()`, `iselDfp64Expr()`, `iselDfp128Expr()`, `iselFp128Expr()`, `iselVecExpr()`, `add_to_sp()`, and `doHelperCall()`.

## Control Flow

The visible `Ist_WrTmp` tail copies computed expression values into the virtual register assigned to the destination temporary:

- For 32-bit mode `Ity_I128`, it uses four 32-bit HRegs and emits four integer moves. This case begins before the chunk and ends at lines 6805-6813.
- `Ity_I1` is selected as a condition code and materialized with `PPCInstr_Set`.
- `Ity_F64`, `Ity_F32`, `Ity_D32`, `Ity_D64`, `Ity_F128`, and `Ity_V128` are selected with their floating, decimal floating, or vector expression selectors and copied with the matching PPC unary move instruction.
- `Ity_D128` is represented as an HReg pair from `lookupIRTempPair()`, selected with `iselDfp128Expr()`, and copied as two decimal floating moves.

`Ist_LLSC` first verifies statement endianness and address width against host mode. Load-linked (`storedata == NULL`) selects the address into a word register, looks up the result temp, and emits `PPCInstr_LoadL()` for 1, 2, 4, or 8 bytes; 8-byte LL is allowed only in 64-bit mode. Store-conditional selects the address and store data, emits `PPCInstr_StoreC()`, reads the condition register with `PPCInstr_MfCR()`, shifts bit 29 down to bit 0, masks to one bit, and writes the `Ity_I1` result temp.

`Ist_Dirty` accepts only no-return, `Ity_V128`, and integer returns of width 8, 16, 32, or 64 bits. It delegates argument marshalling and call emission to `doHelperCall()`, then parks the result according to `RetLoc`: no work for `RLPri_None`, copy `%r3` for scalar integer returns in 64-bit mode and small returns in both modes, copy `%r3:%r4` for `Ity_I64` in 32-bit mode, or load a `V128` result from the helper stack return slot and restore the stack pointer.

`Ist_MBE` emits `PPCInstr_MFence()` only for `Imbe_Fence`. `Ist_IMark`, `Ist_AbiHint`, and `Ist_NoOp` return without emitting executable code.

`Ist_Exit` validates that the destination constant has the host word-size tag, selects the guard as a `PPCCondCode`, and builds a current-instruction-address addressing mode at `offsIP` relative to guest state pointer register `r31`. For constant boring or call exits, it emits `PPCInstr_XDirect()` when chaining is enabled, setting `toFastEP` for forward edges past `env->max_ga`; otherwise it emits an assisted boring transfer. Selected assisted jump kinds are handled with `PPCInstr_XAssisted()`. Other jump kinds fail selection.

`iselNext()` mirrors much of `Ist_Exit` for the unconditional block terminator. Constant boring/call destinations can become `PPCInstr_XDirect()` or assisted boring transfers. Non-constant boring, return, or call destinations become `PPCInstr_XIndir()` when chaining is enabled and assisted boring transfers otherwise. The same assisted jump-kind list as `Ist_Exit` emits `PPCInstr_XAssisted()`. Any unhandled kind is printed and asserted.

`iselSB_PPC()` is linear setup followed by statement iteration: validate host architecture and hwcaps, derive IR endianness from `archinfo_host->endness`, initialize environment fields, allocate virtual registers for every IR temp, emit event/profiling prologue instructions, call `iselStmt()` for each IR statement, call `iselNext()` for the block terminator, and return the code array.

## State And Data Effects

- `env->code` is populated through `addInstr()` with PPC host instruction objects. This chunk emits moves, LL/SC instructions, CR reads and shifts, dirty helper calls through earlier helper code, memory fences, direct/indirect/assisted exits, event checks, and profiling increments.
- `env->vreg_ctr` is initialized to zero and then advanced while `iselSB_PPC()` allocates virtual HRegs for all IR temporaries and when statement selection needs scratch registers such as the LL/SC store-conditional result path.
- `env->vregmapLo`, `env->vregmapMedLo`, `env->vregmapMedHi`, and `env->vregmapHi` are allocated and filled once in `iselSB_PPC()`. In 64-bit mode, only low and middle-low maps are used; in 32-bit mode, the high maps support 128-bit temporaries split into four 32-bit registers.
- `env->mode64`, `env->type_env`, `env->chainingAllowed`, `env->max_ga`, `env->hwcaps`, `env->previous_rm`, and `env->vbi` are initialized before any statement selection. Later helper selectors rely on these fields for register class, ABI, guest address, hardware capability, and rounding-mode decisions.
- The generated event check uses `offs_Host_EvC_Counter` and `offs_Host_EvC_FailAddr` relative to guest state pointer `r31`. Optional profiling emits a placeholder `PPCInstr_ProfInc()` that later patching code must update with the real counter address.
- Dirty helper calls can temporarily adjust the host stack for vector returns. In this chunk, V128 returns are loaded from the stack relative to `StackFramePtr(mode64)`, then `add_to_sp()` restores the adjustment reported by `doHelperCall()`.

## Dependencies

- VEX IR types and statements: `IRSB`, `IRStmt`, `IRDirty`, `IRExpr`, `IRConst`, `IRType`, `IRJumpKind`, `IRTemp`, `IREndness`, `Ity_*`, `Ist_*`, `Ijk_*`, `Iex_Const`, and `Ico_U32/U64`.
- PPC selector environment and register helpers from earlier in this file: `ISelEnv`, `lookupIRTemp*`, `newVRegI`, `mkHReg`, `HRcInt32`, `HRcInt64`, `HRcFlt64`, `HRcVec128`, `hregPPC_GPR3()`, `hregPPC_GPR4()`, `hregPPC_GPR31()`, `StackFramePtr()`, and `GuestStatePtr()`.
- PPC instruction constructors declared in `host_ppc_defs.h`: `PPCInstr_Set`, `PPCInstr_FpUnary`, `PPCInstr_Dfp64Unary`, `PPCInstr_AvUnary`, `PPCInstr_LoadL`, `PPCInstr_StoreC`, `PPCInstr_MfCR`, `PPCInstr_Shft`, `PPCInstr_Alu`, `PPCInstr_AvLdSt`, `PPCInstr_MFence`, `PPCInstr_XDirect`, `PPCInstr_XIndir`, `PPCInstr_XAssisted`, `PPCInstr_EvCheck`, and `PPCInstr_ProfInc`.
- Return-location helpers and ABI rules: `RetLoc`, `mk_RetLoc_INVALID()`, `is_sane_RetLoc()`, `RLPri_None`, `RLPri_Int`, `RLPri_2Int`, and `RLPri_V128SpRel`. Their concrete setup is performed by `doHelperCall()` earlier in the file.
- Host architecture metadata: `VexArchPPC32`, `VexArchPPC64`, `VexArchInfo::hwcaps`, `VexArchInfo::endness`, `VEX_HWCAPS_PPC32_*`, `VEX_HWCAPS_PPC64_*`, `VexEndnessBE`, and `VexEndnessLE`.
- Allocation and diagnostics: `LibVEX_Alloc_inline()`, `newHInstrArray()`, `addHInstr()`, `vassert()`, `vpanic()`, `vex_printf()`, `ppIRStmt()`, `ppIRExpr()`, `ppIRJumpKind()`, and `ppIRType()`.

## Risks And Invariants

- The assisted jump-kind lists in `Ist_Exit` and `iselNext()` are explicitly required to stay in sync. Adding or removing an `IRJumpKind` in only one list would make conditional exits and block terminators diverge.
- Endianness and address-width checks are hard gates for LL/SC. Unsupported combinations fall to `stmt_fail`; a caller producing mismatched IR endianness or word size will panic rather than generate fallback code.
- Store-conditional success extraction assumes the relevant condition-register bit is recoverable by shifting `mfcr` right by 29 and masking one bit. That convention must match the lowering of `PPCInstr_StoreC()` in the PPC backend.
- Dirty helper return handling supports only a subset of IR return types in this statement path. Floating, decimal floating, I128, and V256 returns are rejected here even if other helper-call paths elsewhere may handle more cases.
- `Ity_V128` dirty returns use stack-return space allocated by `doHelperCall()`. The chunk assumes `rloc.spOff` and `addToSp` agree with the stack adjustment performed earlier; otherwise the generated load or stack restoration would be wrong.
- Forward-edge fast-entry detection compares a constant destination with `env->max_ga`. The correctness of skipping destination event checks depends on `max_ga` representing the highest-addressed byte of the current guest block, as documented in `ISelEnv`.
- `iselSB_PPC()` asserts that PPC32 host mode has no PPC64 hwcaps and PPC64 host mode has no PPC32 hwcaps. Mixed capability masks are treated as internal errors.
- IR temporary register allocation is type-sensitive and must remain consistent with lookup helpers used throughout the file. For example, 32-bit `Ity_I128` temps require all four maps, while 64-bit `Ity_I128` and `Ity_D128` require only a pair.
- The first emitted instruction is required to be `PPCInstr_EvCheck()`. Later runtime and patching logic may depend on this prologue layout.
- `PPCInstr_ProfInc()` intentionally contains a placeholder counter address. It is only correct if `LibVEX_patchProfCtr` or equivalent later patching runs before execution.

## Unresolved Cross-Chunk References

- Lines before 6805 contain the start of `iselStmt()` and the beginning of the `Ist_WrTmp` case, including scalar integer, 64-bit pair, and 128-bit expression selection setup. This chunk starts after `iselInt128Expr_to_32x4()` has already been called for the 32-bit `Ity_I128` path.
- The expression selectors used here (`iselWordExpr_R`, `iselCondCode`, floating/decimal/vector selectors, and integer pair/quad selectors) are defined earlier in the same oversized file and are not visible in this chunk.
- `doHelperCall()` is called in this chunk but defined earlier. Its argument marshalling, stack allocation for vector returns, conditional-call behavior, and `RetLoc` assignment are necessary to fully validate the `Ist_Dirty` result handling here.
- `PPCInstr_*` constructors and the later PPC emitter/pretty-printer behavior are outside this chunk in `host_ppc_defs.h` and `host_ppc_defs.c`. This chunk records the intended pseudo-instruction sequence but not final machine encoding.
- The generated `HInstrArray` returned by `iselSB_PPC()` is consumed by later VEX register allocation, emission, chaining, and profiling patching stages outside this chunk.
- The file ends at line 7427, so there is no later in-file code in this source path. Cross-file consumers of `iselSB_PPC()` and the translation pipeline are outside the requested range.
