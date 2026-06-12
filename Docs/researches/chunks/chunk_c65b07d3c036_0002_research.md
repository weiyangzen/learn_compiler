# Chunk Research: chunk_c65b07d3c036_0002

Source path: `sources/valgrind/memcheck/mc_translate.c`  
Line range: 7511-9187

## Scope

This chunk begins in the middle of `schemeE()` and continues through the end of `mc_translate.c`. It covers the tail of origin-expression propagation, origin statement instrumentation, post-instrumentation tidying, startup checks for tidy helper matching, pre-instrumentation block analysis, and the public Memcheck instrumentation entry point.

## APIs and Local Entry Points

- `schemeE(MCEnv* mce, IRExpr* e)` tail, visible from line 7511 through 7622: recursively computes a 32-bit origin (`B`) atom for IR expressions when `MC_(clo_mc_level) == 3`.
- `do_origins_Dirty(MCEnv* mce, IRDirty* d)` at lines 7625-7827: propagates origin tags through dirty helper inputs and side effects.
- `do_origins_Store_guarded`, `do_origins_Store_plain`, `do_origins_StoreG`, `do_origins_LoadG` at lines 7831-7890: origin handling for stores and guarded loads/stores.
- `schemeS(MCEnv* mce, IRStmt* st)` at lines 7893-7989: statement-level origin instrumentation dispatcher.
- `sameIRValue`, `check_or_add`, and `is_helperc_value_checkN_fail` at lines 8098-8217: helpers for eliminating duplicate value-check failure calls in final tidy.
- `MC_(final_tidy)(IRSB* sb_in)` at lines 8222-8267: exported post-pass that replaces repeated guarded `MC_(helperc_value_check{0,1,4,8}_fail_{no_o,w_o})` dirty calls with `IRStmt_NoOp()`.
- `MC_(do_instrumentation_startup_checks)(void)` at lines 8277-8327: exported assertion checks for helper-name recognition.
- `isBogusAtom`, `containsBogusLiterals`, `noteTmpUsesIn`, and `preInstrumentationAnalysis` at lines 8333-8809: pre-pass for literal detection and `HowUsed` classification.
- `MC_(instrument)(...)` at lines 8812-9182: exported main VEX instrumentation callback for Memcheck.

## Control Flow

Origin expression flow:

- The visible tail of `schemeE()` handles `GetI`, `CCall`, `Load`, `ITE`, `Qop`, `Triop`, `Binop`, `Unop`, `Const`, `RdTmp`, and `Get`.
- `GetI` reads the origin-track shadow register array at `descr->base + 2 * layout->total_sizeB`, narrows it to 32 bits, merges it with the origin of the index expression, and returns the max origin.
- `CCall` folds origins from non-excluded arguments using `cee->mcx_mask`.
- Loads delegate to `gen_load_b()`, while composite expressions recursively fold child origins using `gen_maxU32()`.
- CAS comparison pseudo-ops intentionally return `mkU32(0)` as always-defined, relying on rationale elsewhere in the file.

Origin statement flow:

- `do_origins_Dirty()` first computes the origin of the dirty guard, then folds in unmasked dirty arguments, read/modify guest state ranges, memory address origins, and guarded memory read origins.
- It redistributes the resulting 32-bit origin to the dirty temp destination, written/modified guest state shadow slots, and written/modified memory bytes.
- Guest state is processed in up-to-4-byte slices and mapped through `MC_(get_otrack_shadow_offset)`. Memory effects are split into 4-, 2-, then 1-byte operations.
- Guarded guest-state writes preserve the old origin slot when the guard is false via an `IRExpr_ITE`.
- `schemeS()` dispatches statement kinds to origin-specific helpers before the original statement is copied by `MC_(instrument)`. It skips `AbiHint`, no-ops, exits, marks, and memory bus events. CAS origin work is not handled here; the later main loop delegates CAS entirely to `do_shadow_CAS()`.

Final tidy flow:

- `MC_(final_tidy)()` scans statements forward.
- For dirty statements whose callee name matches one of the value-check fail helpers, it checks whether the same callee address and an equivalent guard expression have already appeared.
- If so, the dirty call is replaced with `IRStmt_NoOp()`. Otherwise, the pair is recorded in a bounded 16-entry sliding window.
- `sameIRValue()` only proves equality for constants, tmp reads, unary/binary expressions, and ITEs. It deliberately returns false for `Get`, `GetI`, and `Load` because those are not SSA-stable.

Pre-instrumentation analysis flow:

- `preInstrumentationAnalysis()` allocates one `HowUsed` slot per original temp and performs one reverse pass over the input IRSB.
- It also checks for "bogus" magic literals via `containsBogusLiterals()` and `isBogusAtom()`.
- Jump targets, load/store addresses, exits, `PutI` indices, `GetI` indices, and LLSC addresses are marked `HuPCa` where the value is only PCast/address-tested.
- General data uses are marked `HuOth`.
- Add32/Add64 operands inherit the demand on the result, allowing address-only add trees to use cheaper definedness propagation in auto mode.

Main instrumentation flow:

- `MC_(instrument)()` rejects host/guest word-size mismatches, copies the input IRSB without statements, initializes `MCEnv`, and selects cheap/expensive/auto detail levels from `MC_(clo_expensive_definedness_checks)`.
- In `EdcAUTO`, target-specific defaults are set with `VGA_*` conditionals, then `preInstrumentationAnalysis()` is used. If bogus literals are present, all operations are forced expensive and the temporary-use analysis is discarded.
- A `tmpMap` extended array is initialized with one original-temp entry per input temp.
- Preamble statements before the first `Ist_IMark` are copied without normal instrumentation, then any preamble temps are given defined V shadows and, at memcheck level 3, zero origin B shadows.
- The main loop optionally runs `schemeS()` for origin tracking, then emits V-bit/value instrumentation per statement kind and finally copies the original statement, except CAS, which is copied internally by `do_shadow_CAS()`.
- After all statements, the block `next` expression is checked with `complainIfUndefined()`. Temporary maps and analysis memory are freed before returning the output IRSB.

## State and Data Dependencies

- `MCEnv` is the central mutable instrumentation state. This chunk uses `mce->sb`, `mce->layout`, `mce->hWordTy`, `mce->tmpMap`, `mce->tmpHowUsed`, `mce->dlbo`, and `mce->trace`.
- Origin state is encoded as 32-bit B shadow values. Guest register origins live in a second shadow area at offsets based on `2 * layout->total_sizeB`.
- V-bit shadow state is produced in the main `MC_(instrument)()` switch through helpers such as `expr2vbits()`, `do_shadow_PUT()`, `do_shadow_Store()`, `do_shadow_Dirty()`, and related routines defined earlier.
- `tmpMap` must stay aligned with `sb_out->tyenv->types_used`; the final assertion at line 9173 checks that no temp-management drift occurred.
- `tmpHowUsed` is optional. When present, it drives auto detail selection for expression instrumentation; when absent, statement `WrTmp` uses default-safe `HuOth`.
- `Pairs` in final tidy is a bounded local cache for `(callee address, guard expression)` pairs, with an extra sentinel entry used for bounds checking.

## External and Cross-File Dependencies

- VEX IR APIs and types: `IRSB`, `IRStmt`, `IRExpr`, `IRDirty`, `IRStoreG`, `IRLoadG`, `IRRegArray`, `IRCAS`, `IRTemp`, `IRType`, `Iex_*`, `Ist_*`, `Iop_*`, `ILGop_*`, `Ifx_*`, `IRStmt_*`, `IRExpr_*`, `mkIRPutI`, `mkIRRegArray`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, `isFlatIRStmt`, and pretty-printers.
- Valgrind core utilities: `VG_(calloc)`, `VG_(free)`, `VG_(newXA)`, `VG_(addToXA)`, `VG_(sizeXA)`, `VG_(deleteXA)`, `VG_(hintSizeXA)`, `VG_(memset)`, `VG_(strcmp)`, `VG_(printf)`, and `VG_(tool_panic)`.
- Memcheck globals/options: `MC_(clo_mc_level)`, `MC_(clo_expensive_definedness_checks)`, `MC_(get_otrack_shadow_offset)`, and `MC_(get_otrack_reg_array_equiv_int_type)`.
- Architecture conditionals `VGA_x86`, `VGA_amd64`, `VGA_ppc64le`, `VGA_arm64`, and `VGA_arm` tune auto instrumentation detail.

## Risks and Edge Cases

- The chunk starts mid-`schemeE()`; the behavior for earlier expression tags and the setup contract for this function are outside this report's line range.
- `schemeE()` contains FIXME comments for `Iex_Get` and `schemeS()` contains one for `Ist_Put`: both return or insert `IRExpr_Get(...)` directly even though the surrounding convention expects atoms.
- `do_origins_Dirty()` assumes dirty metadata accurately describes all guest state and memory effects. Missing `fxState`, `mFx`, or `mcx_mask` metadata can cause under-propagated origins.
- Dirty memory and guest-state origin propagation is chunked into 4/2/1-byte pieces; incorrect offset/size handling would smear origins or miss trailing bytes.
- Guarded origin writes rely on repeated evaluation or assignment of guards; correctness depends on guard expressions being safe in this IR context and optimization removing redundant computations.
- `sameIRValue()` is intentionally conservative. That avoids unsafe deletion but may leave redundant checks when guards are semantically equivalent but not syntactically handled.
- `is_helperc_value_checkN_fail()` depends on exact helper symbol names. `MC_(do_instrumentation_startup_checks)()` covers current expected names, but new helper variants must update both the matcher and startup checks.
- `containsBogusLiterals()` assumes flat IR and panics on unexpected expression shapes. It is safe only after upstream VEX flattening invariants hold.
- `preInstrumentationAnalysis()` comments acknowledge possible imprecision for `StoreG` and `LoadG`, currently marking address, data/alt, and guard as `HuOth` rather than potentially cheaper address-only use.
- `MC_(instrument)()` assumes every block has at least one `Ist_IMark`; it asserts after copying the preamble.
- CAS is a special path: origin handling is skipped in `schemeS()` and must be done by `do_shadow_CAS()` earlier in the file. Bugs there would bypass this chunk's normal origin pipeline.

## Unresolved Cross-Chunk References

- The definition start of `schemeE()` is before line 7511, including earlier expression cases and its full preconditions.
- `zWidenFrom32()`, `narrowTo32()`, `gen_maxU32()`, `gen_load_b()`, `gen_guarded_load_b()`, `gen_store_b()`, `expr2ori_Load_guarded_General()`, `findShadowTmpB()`, `findShadowTmpV()`, `assign()`, `assignNew()`, `stmt()`, `mkU32()`, `mkexpr()`, and `definedOfType()` are defined before this chunk.
- Value-shadow helpers called by `MC_(instrument)()` are outside this range: `expr2vbits()`, `do_shadow_PUT()`, `do_shadow_PUTI()`, `do_shadow_Store()`, `do_shadow_StoreG()`, `do_shadow_LoadG()`, `do_shadow_Dirty()`, `do_AbiHint()`, `do_shadow_CAS()`, `do_shadow_LLSC()`, and `complainIfUndefined()`.
- Data structures and enums such as `MCEnv`, `TempMapEnt`, `HowUsed`, `HuUnU`, `HuPCa`, `HuOth`, `DetailLevelByOp`, `DLcheap`, `DLauto`, `DLexpensive`, and `Edc*` are declared earlier.
- Comments referenced by this chunk, including `COMMENT_ON_CasCmpEQ` and CAS-origin rationale in `do_shadow_CAS()`/`do_shadow_LLSC()`, are outside the visible line range.
