# Chunk Research: chunk_e5e1828434bf_0002

Source path: `sources/valgrind/VEX/priv/host_mips_isel.c`
Line range: 6887-7541

## Scope

This chunk is the tail of the MIPS VEX instruction selector. It starts in the middle of `iselStmt`'s `Ist_Store` case, then covers the remaining statement selectors, the `iselNext` basic-block terminator selector, and the public top-level `iselSB_MIPS` entry point. The selected code appends `MIPSInstr` nodes into an `HInstrArray` for MIPS32 or MIPS64 hosts.

The range is not self-contained at the start: lines 6844-6886 define the beginning of `iselStmt`, the `Ist_Store` switch case, `tyd`, `am_addr`, and integer/vector store handling. Lines 6887-7541 finish that case and all later logic.

## APIs And Exported Surface

- `iselSB_MIPS(const IRSB* bb, VexArch arch_host, const VexArchInfo* archinfo_host, const VexAbiInfo* vbi, Int offs_Host_EvC_Counter, Int offs_Host_EvC_FailAddr, Bool chainingAllowed, Bool addProfInc, Addr max_ga)` is the exported selector entry point in this chunk. It returns an `HInstrArray*` containing selected MIPS virtual instructions for one VEX `IRSB`.
- `iselNext(ISelEnv* env, IRExpr* next, IRJumpKind jk, Int offsIP)` is a static helper introduced in this chunk. It selects the final block transfer after all statements are processed.
- The chunk completes static `iselStmt(ISelEnv* env, IRStmt* stmt)`, handling statement tags `Ist_Store`, `Ist_Put`, `Ist_WrTmp`, `Ist_Dirty`, `Ist_LLSC`, `Ist_CAS`, `Ist_IMark`, `Ist_AbiHint`, `Ist_NoOp`, and `Ist_Exit`.
- It emits host instruction constructors from `host_mips_defs.h`, including `MIPSInstr_Store`, `MIPSInstr_FpLdSt`, `MIPSInstr_MsaMi10`, `MIPSInstr_MsaElm`, `MIPSInstr_LoadL`, `MIPSInstr_StoreC`, `MIPSInstr_Cas`, `MIPSInstr_XDirect`, `MIPSInstr_XIndir`, `MIPSInstr_XAssisted`, `MIPSInstr_EvCheck`, and `MIPSInstr_ProfInc`.
- It relies on helper selectors defined earlier in the file: `iselWordExpr_R`, `iselWordExpr_AMode`, `iselInt64Expr`, `iselInt128Expr`, `iselFltExpr`, `iselDblExpr`, `iselV128Expr`, and `iselCondCode`.

## Statement Selection

- `Ist_Store` continuation, lines 6887-6908: after earlier integer/vector store paths, this chunk handles floating stores. `Ity_F32` uses `iselFltExpr` and emits a 4-byte FP store. `Ity_F64` uses `iselFltExpr` on MIPS64 but `iselDblExpr` on MIPS32, emitting an 8-byte FP store in both cases. Unsupported data types fall through to statement failure.
- `Ist_Put`, lines 6911-6982: writes guest-state fields using `GuestStatePointer(mode64)` plus the IR guest offset. Integer-like `Ity_I8/I16/I32` and MIPS64 `Ity_I64` use `MIPSInstr_Store`. MIPS32 `Ity_I64` is split into low and high 32-bit stores at `offset` and `offset + 4`. `Ity_F32/F64` use FP stores, with MIPS32 `F64` selected through `iselDblExpr`. `Ity_V128` requires `has_msa`; little-endian builds require 8-byte aligned offsets and store with `MSA_D` using `offset >> 3`, while big-endian builds construct an address register and store with `MSA_B`.
- `Ist_WrTmp`, lines 6984-7050: materializes IR temporaries into preallocated virtual HRegs. Scalar integer temps use `mk_iMOVds_RR`. MIPS32 `Ity_I64` temps are represented by two 32-bit virtual regs via `lookupIRTemp64`; MIPS64 `Ity_I128` temps are represented by a pair via `lookupIRTempPair`. `Ity_F32` and `Ity_F64` are copied with FP unary moves. `Ity_V128` requires MSA and uses `MSA_MOVE`.
- `Ist_Dirty`, lines 7052-7139: validates helper-call return type, calls `doHelperCall`, then parks the return in the destination temp. Void returns assert no return location and no stack adjustment. Integer returns are taken from `$v0` (`hregMIPS_GPR2`); MIPS32 `Ity_I64` uses `$v0/$v1` (`GPR2/GPR3`) into the temp's low/high pair. `Ity_V128` requires an `RLPri_V128SpRel` stack return, loads the vector from `StackPointer(mode64) + rloc.spOff`, and restores the stack with `add_to_sp(addToSp)`.
- `Ist_LLSC`, lines 7141-7188: implements load-linked and store-conditional for `Ity_I32`, plus `Ity_I64` only in MIPS64 mode. MIPS32 addresses must be `Ity_I32`. LL emits `MIPSInstr_LoadL`; SC first copies the store data into the result temp register, then emits `MIPSInstr_StoreC`, relying on SC to overwrite that register with the success/failure result.
- `Ist_CAS`, lines 7190-7203: handles only single-word CAS where `oldHi == IRTemp_INVALID`. It selects `oldLo`, `addr`, `expdLo`, and `dataLo`, then emits a 4-byte or 8-byte `MIPSInstr_Cas` based on `oldLo`'s type. Double-width CAS is ignored by this case and returns without emitting code.
- `Ist_IMark`, `Ist_AbiHint`, and `Ist_NoOp`, lines 7205-7219: intentionally emit no executable code.
- `Ist_Exit`, lines 7221-7287: selects conditional exits. It validates constant destination width against `mode64`, selects the guard condition with `iselCondCode`, and builds a guest-PC writeback address from `offsIP` and `GuestStatePointer`. `Ijk_Boring` and `Ijk_Call` to known destinations use `MIPSInstr_XDirect` when chaining is allowed, otherwise `MIPSInstr_XAssisted`. Other recognized assisted jump kinds emit `XAssisted`; unrecognized kinds go to `stmt_fail`.
- `stmt_fail`, lines 7293-7296: prints the failing statement tag and pretty-printed IR statement, then panics.

## Terminator Selection

- `iselNext` mirrors much of `Ist_Exit` for the block's mandatory final transfer. It traces the final `PUT(offsIP)` when `VEX_TRACE_VCODE` is enabled.
- Constant `next` plus `Ijk_Boring` or `Ijk_Call` selects a direct transfer. With chaining enabled it emits `MIPSInstr_XDirect` and computes `toFastEP` by comparing the destination address against `env->max_ga`; without chaining it computes the destination into a register and emits `XAssisted`.
- `Ijk_Boring`, `Ijk_Ret`, and `Ijk_Call` for arbitrary `next` expressions select the destination into a register. Chaining emits `MIPSInstr_XIndir`; otherwise it emits `XAssisted` with `Ijk_Boring`.
- Assisted final jump kinds recognized here are `Ijk_ClientReq`, `Ijk_EmFail`, `Ijk_EmWarn`, `Ijk_NoDecode`, `Ijk_NoRedir`, `Ijk_SigBUS`, `Ijk_SigILL`, `Ijk_SigTRAP`, `Ijk_SigFPE_IntDiv`, `Ijk_SigFPE_IntOvf`, `Ijk_Sys_syscall`, and `Ijk_InvalICache`.
- If no terminator case matches, the function prints the unresolved next expression and jump kind and asserts.

## Top-Level Selection Flow

- `iselSB_MIPS` starts by copying host hardware capabilities from `archinfo_host`, checking that the host arch is MIPS32 or MIPS64, checking that the processor company ID is one of the accepted MIPS/Cavium/Broadcom/NetLogic/Ingenic/legacy IDs, and checking host endianness.
- It sets file-scope selector mode state: `mode64`, `fp_mode64`, `has_msa`, and `hwcaps_host`. It also initializes an `ISelEnv` with matching per-block fields.
- It creates the output instruction array with `newHInstrArray`, attaches the block type environment, allocates `vregmap` and `vregmapHI` arrays sized to `bb->tyenv->types_used`, and records `chainingAllowed` and `max_ga`.
- It preallocates virtual registers for every IR temporary. Integer temps become `HRcInt64` on MIPS64 and `HRcInt32` on MIPS32. MIPS32 `Ity_I64` receives a primary low register plus a high register in `vregmapHI`; MIPS64 `Ity_I128` similarly receives two 64-bit integer registers. `Ity_F32` maps to `HRcFlt64` on MIPS64 and `HRcFlt32` on MIPS32; `Ity_F64` maps to `HRcFlt64`; `Ity_V128` maps to `HRcVec128`.
- It emits `MIPSInstr_EvCheck` as the first instruction using the host event-counter and fail-address offsets from `GuestStatePointer`. If `addProfInc` is set, it emits a placeholder `MIPSInstr_ProfInc` that will be patched later by profiling support.
- It iterates all `bb->stmts` through `iselStmt`, then selects the final terminator through `iselNext`, stores the final virtual-register count in `env->code->n_vregs`, and returns the instruction array.

## State And Data Effects

- The primary mutated state is `env->code`, via repeated `addInstr`, and `env->vreg_ctr`, via top-level temp allocation and earlier helper-created scratch regs.
- File-scope globals `mode64`, `fp_mode64`, `hwcaps_host`, and `has_msa` are assigned in `iselSB_MIPS` and then used by this chunk's statement/terminator selection and earlier helpers. This makes selector state process-global rather than purely local to `ISelEnv`.
- `env->vregmap` and `env->vregmapHI` are allocated with `LibVEX_Alloc_inline`; ownership follows VEX allocation conventions outside this chunk.
- Guest state writes are represented as stores relative to fixed host register `GuestStatePointer(mode64)`, defined in `host_mips_defs.h` as MIPS GPR23.
- Stack effects are limited in this chunk to vector helper returns: `doHelperCall` may leave stack space for vector returns, and `Ist_Dirty` restores it with `add_to_sp`. The stack pointer is `StackPointer(mode64)`, MIPS GPR29.
- Control-flow effects are represented by pseudo-instructions `XDirect`, `XIndir`, and `XAssisted`, each carrying the address mode used to update guest IP before leaving the block.

## Dependencies

- IR typing and shapes come from VEX IR APIs: `IRSB`, `IRStmt`, `IRExpr`, `IRDirty`, `IRCAS`, `IRType`, `IRTemp`, `IRJumpKind`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, pretty-printers, and constructors such as `IRExpr_Const`.
- Host register and instruction abstractions come from `host_generic_regs.h` and `host_mips_defs.h`: `HReg`, `HInstrArray`, `RetLoc`, `RLPri_*`, register classes, `GuestStatePointer`, `StackPointer`, `$v0/$v1` helpers, `MIPSAMode_IR`, and all `MIPSInstr_*` constructors.
- Helper-call ABI handling depends on earlier `doHelperCall`, including argument marshalling, conditional helper-call guards, return-location selection, and stack adjustment.
- Expression lowering depends on earlier selector helpers for integer, floating, vector, addressing-mode, and condition-code selection.
- Hardware capability macros `VEX_MIPS_HOST_FP_MODE`, `VEX_MIPS_PROC_MSA`, `VEX_MIPS_COMP_ID`, and processor-company constants determine accepted hosts and feature-gated vector paths.

## Risks And Failure Modes

- The chunk starts mid-`Ist_Store`; interpreting line 6887 alone requires earlier code to know that integer, vector, and MIPS32 split-I64 store paths have already returned.
- MIPS32 64-bit store ordering differs by path: generic `Ist_Store` stores `vHi` at offset 0 and `vLo` at offset 4 in lines just before the chunk, while `Ist_Put` in this chunk stores `vLo` at `offset` and `vHi` at `offset + 4`. This may be intentional because guest-state layout and memory endianness paths differ, but it is a cross-chunk point to verify.
- `Ist_CAS` silently returns for double-width CAS (`oldHi != IRTemp_INVALID`) and for unsupported `oldLo` types. If such IR can reach this backend, it may produce a missing-code-generation bug rather than `stmt_fail`.
- `Ist_LLSC` is explicitly labeled a temporary MIPS solution; the comment warns that reading the locked address between LL and SC can make SC fail. Any added instrumentation or helper sequence around LL/SC must preserve that constraint.
- `Ist_Dirty` accepts `Ity_V128` returns but rejects `Ity_F32/F64`, `Ity_I1`, and other types by falling to `stmt_fail`. Upstream IR lowering must avoid those helper return types for this backend.
- `Ity_V128` paths assert `has_msa`. If vector IR reaches a non-MSA MIPS host, the selector aborts rather than lowering through scalar code.
- `MIPSInstr_MsaMi10` has a signed 10-bit immediate field, but the big-endian `Ist_Put` vector path only asserts the offset fits 15 bits before materializing an address with an immediate ALU op. The exact immediate validity is split between the ALU helper and MSA helper definitions outside this chunk.
- `Ist_Exit` and `iselNext` jump-kind support lists are almost, but not exactly, identical: `Ist_Exit` includes `Ijk_Yield`, while `iselNext` includes `Ijk_SigILL`. The comments say to keep them in sync, so this mismatch is an important maintenance risk.
- `iselSB_MIPS` ignores `vbi`; ABI decisions are handled elsewhere or fixed for this backend. Any future ABI option exposed through `VexAbiInfo` would not affect selection unless this function is updated.
- `iselSB_MIPS` assigns `env->hwcaps` twice and relies on file-scope `mode64` in many helpers despite also carrying `env->mode64`. This duplicated state can become inconsistent if the selector is ever made reentrant or used concurrently.

## Unresolved Cross-Chunk References

- Lines 6844-6886 are needed for the full `iselStmt` prologue and the beginning of `Ist_Store`, including `tyd`, `am_addr`, V128 store handling, integer stores, and the MIPS32 split-I64 memory store path.
- Earlier helper definitions are needed to know exact instruction sequences emitted by expression selection, addressing-mode selection, condition-code selection, helper calls, virtual-register creation, and stack adjustment.
- `host_mips_defs.h` and `host_mips_defs.c` define the semantics, register uses, printing, register allocation metadata, and final emission behavior for the `MIPSInstr_*` constructors used here.
- The actual VEX dispatcher and register-allocation pipeline that call `iselSB_MIPS`, allocate real registers, patch profile counters, and encode chain/assisted exits are outside this chunk.
- The intended handling of double-width CAS, vector IR on non-MSA hosts, and the `Ist_Exit`/`iselNext` jump-kind mismatch requires confirmation from neighboring chunks or backend tests.
