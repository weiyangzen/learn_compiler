## `sources/llvm-project/llvm/lib/Target/X86/X86InstrConditionalCompare.td`
- Purpose: defines x86 conditional compare/test instructions `ccmp` and `ctest` as TableGen records, including reg/reg, reg/imm, reg/mem, and mem/reg forms.
- Important symbols/config: `BinCondOp` is the core template. It marks ops `isCodeGenOnly`, `ForceDisassemble`, `Uses/Defs = [EFLAGS]`, `hasTwoConditionalOps = 1`, EVEX encoding, `T_MAP4`, and `Requires<[In64BitMode]>`. `ImmT` is derived from operand type with nested `!if`.
- Dependencies: uses `Format`, `X86TypeInfo`, register/memory operand classes, `SchedRW` classes, and the `X86ccmp`/`X86ctest` DAG nodes and `X86ctestpat` fragment defined elsewhere.
- Integration role: bridges SelectionDAG nodes to concrete machine instructions via `Pat` rules; the `_REV`/memory variants expose exact encodings even when some are primarily for disassembly/codegen plumbing.
- Risks: conditional operands are extra hidden semantics beyond ordinary compare/test; immediate-width selection is easy to break; `ctest` patterns rely on the duplicated-`and` fragment `X86ctestpat`, so matching behavior is less obvious than plain compares.
- Study notes: start with `BinCondOp`, then scan the `CCMP*`/`CTEST*` defs, then the bottom `Pat` rules to see which forms are actually selected.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrControl.td`
- Purpose: declares x86 control-flow instructions: returns, jumps, conditional branches, calls, tail calls, far transfers, thunk pseudos, and related special forms.
- Important symbols/config: heavy use of per-record flags like `isBranch`, `isTerminator`, `isBarrier`, `isCall`, `isReturn`, `Uses = [EFLAGS]/[ESP]/[RSP]/[SSP]`, and `SchedRW = [WriteJump|WriteJumpLd]`. Many mode predicates gate 16/32/64-bit variants.
- Dependencies: depends on instruction templates like `I`, `Ii8PCRel`, `PseudoI`; condition-code operands; `X86retglue`, `X86iret`, `X86brcond`, `X86call`, `X86NoTrackCall`, `X86NoTrackBrind` DAG nodes from fragments.
- Integration role: this is the central declarative map from IR/SelectionDAG control-flow nodes to architectural encodings and to codegen-only pseudos later expanded or lowered, including MC-lowering substitutions noted in comments.
- Risks: many instructions exist only for codegen or only for the disassembler (`ForceDisassemble`), so opcode availability is not the same as instruction selection availability; 32/64-bit mode predicates and special Win64 `REX_W` forms make tail-call/call lowering sensitive to ABI details.
- Study notes: read in layers: real returns/jumps/calls first, then pseudos (`RET`, `IRET`, `TCRETURN*`, `TAILJMP*`), then special security/import-thunk forms.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrExtension.td`
- Purpose: defines sign-extension and zero-extension instructions plus related pattern mappings for x86 integer widening.
- Important symbols/config: includes classic accumulator widening ops (`CBW`, `CWDE`, `CDQE`, `CWD`, `CDQ`, `CQO`) and the `MOVSX*`/`MOVZX*` families across sizes. Some records are `isCodeGenOnly` + `ForceDisassemble` to support encodings that are not intended for normal selection.
- Dependencies: uses register/memory classes, load fragments such as `sextloadi32i8` and `zextloadi64i16`, and `SUBREG_TO_REG`/`MOV32rr` patterns for 64-bit zext materialization.
- Integration role: provides canonical pattern-selected extensions for 32/64-bit codegen while also exposing extra decode-only encodings needed by the disassembler.
- Risks: x86-64 high 8-bit register handling is subtle; `_NOREX` variants exist specifically to preserve access to `h` registers, while `MOVSX64rr8` explicitly cannot. The comments around 32->64 zext show that implicit zeroing is preferred but not always legal.
- Study notes: separate “real selection patterns” from “decode-only oddities”; the bottom `Pat` rules explain the backend’s preferred 64-bit zero-extension strategy better than the instruction list alone.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA.td`
- Purpose: defines FMA3 and FMA4 fused multiply-add instruction families, including packed/scalar, register/memory, intrinsic-helper, and commuted opcode forms.
- Important symbols/config: the core multiclasses are `fma3p_rm_{132,213,231}`, `fma3s_rm_{132,213,231}`, `fma3s_rm_int`, `fma4s`, and `fma4p`. Common flags include `Constraints = "$src1 = $dst"`, `isCommutable = 1`, `Uses = [MXCSR]`, and `mayRaiseFPException = 1`.
- Dependencies: relies on `FMA3`/`FMA3S`/`FMA4` instruction templates, vector/scalar register classes, load fragments, SSE execution domains, and FMA-related DAG operators like `any_fma`, `X86any_Fmsub`, `X86Fmaddsub`.
- Integration role: this file is the declarative source for large swaths of FMA encoding space and also encodes how SelectionDAG patterns map scalar-vector moves and operand permutations onto the right 132/213/231 opcode.
- Risks: operand commutation is nontrivial because opcode form changes with operand order; memory forms have stricter commutation limits; duplicate-pattern avoidance is handled by deliberate operand reordering in some `m` patterns, which is easy to miss during maintenance.
- Study notes: first read the top comment on 132/213/231 commuting rules, then inspect one packed multiclass and one scalar multiclass end-to-end, then compare the scalar intrinsic helper patterns near `scalar_fma_patterns`.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.cpp`
- Purpose: implements runtime lookup/classification for FMA3 opcode triplets, grouping 132/213/231 forms and distinguishing broadcast/rounding/masked variants.
- Important symbols/config: macro families (`FMA3GROUP_*`) build static sorted tables `Groups`, `BroadcastGroups`, and `RoundGroups`; `verifyTables()` checks sort order once with `std::atomic<bool>`.
- Dependencies: includes `X86InstrFMA3Info.h`, `X86InstrInfo.h`, and uses `X86II` TSFlag helpers like `getBaseOpcodeFor`, `EncodingMask`, `OpMapMask`, `EVEX_RC`, `EVEX_B`.
- Integration role: `getFMA3Group(unsigned Opcode, uint64_t TSFlags)` is the public query point for code that needs to reason about equivalent FMA3 forms without hardcoding every opcode.
- Risks: the lookup assumes the static tables stay sorted by the same form index used in `partition_point`; the FMA3 recognition filter is encoding/prefix-sensitive, so adding new encodings or prefixes would require table and predicate updates together.
- Study notes: understand the fast-path filter first (`BaseOpcode`, encoding, prefix), then the `FormIndex` computation, then why different tables are selected for EVEX broadcast vs EVEX rounding.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.h`
- Purpose: declares the FMA3 grouping data structure and the public lookup API.
- Important symbols/config: `struct X86InstrFMA3Group` stores `Opcodes[3]`, `Attributes`, form indices (`Form132`, `Form213`, `Form231`), and attribute bits `Intrinsic`, `KMergeMasked`, `KZeroMasked`.
- Dependencies: only depends on `<cstdint>` here; the semantic dependency is on callers passing real x86 opcode numbers and TSFlags.
- Integration role: provides a compact abstraction for “these three opcodes are the same FMA operation in different operand-order forms,” which supports commuting and related transforms.
- Risks: attribute semantics are bitfield-based and additive; misuse could blur intrinsic vs masked distinctions. `operator<` sorts only by `Opcodes[0]`, so table construction must ensure that is the intended key.
- Study notes: this header is small but worth pairing directly with the `.cpp` macros, because the attribute bits and ordering assumptions are only fully clear when both are read together.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFPStack.td`
- Purpose: describes x87 FP-stack instructions, plus pseudo forms used before stackification and patterns for loads/stores/conversions/arithmetic/compares/control.
- Important symbols/config: the file distinguishes pseudo `FpI_`/`FpIf32`/`FpIf64` instruction-selection forms (`*_Fp*`) from real emitted `FPI` forms. FP form metadata (`ZeroArgFP`, `OneArgFPRW`, `CompareFP`, `CondMovFP`) and predicates like `FPStackf32`, `FPStackf64`, `HasCMOV`, `HasSSE3` are central.
- Dependencies: depends heavily on FP-specific DAG nodes and fragments from `X86InstrFragments.td` such as `X86fld`, `X86fst`, `X86fild*`, `X86fist*`, `X86fp_to_i*mem`, plus `FPCW`, `FPSW`, `ST0`, `RSTi` register semantics.
- Integration role: this is the declarative contract between generic FP operations and LLVM’s x87-specific stackifier/emission pipeline; comments explicitly describe the two-phase pseudo-to-real transformation after register allocation.
- Risks: x87 stateful side effects are extensive (`FPCW`, `FPSW`, popping behavior, exception behavior), and many pseudos intentionally hide those details until later passes. Several comments note irregular assembly syntax and even a register allocator workaround for `CWD/CDQ/CQO`-style defs elsewhere.
- Study notes: read the long comment explaining pseudo vs real instruction families before looking at individual defs; then focus on arithmetic multiclasses, load/store families, compare families, and finally the non-instruction `Pat` rules at the bottom.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.cpp`
- Purpose: implements lookup and derived-table construction for x86 register/memory folding, unfolding, and broadcast-folding tables.
- Important symbols/config: includes generated `X86GenFoldTables.inc`; uses `lookupFoldTableImpl` for binary search and debug-time sort/uniqueness checks; builds lazy static helper structs `X86MemUnfoldTable` and `X86BroadcastFoldTable`.
- Dependencies: depends on `X86InstrFoldTables.h`, `X86InstrInfo.h`, `llvm::lower_bound`, `array_pod_sort`, and the generated fold tables plus `TB_*` flag bits from `X86FoldTablesUtils.h`.
- Integration role: this is backend infrastructure for deciding whether a register-form instruction can fold a memory operand, unfold back to a register form, or switch to a broadcast form, which later optimization/isel code can query cheaply.
- Risks: correctness depends on generated table ordering and flag consistency. The unfolding path deliberately drops entries with `TB_NO_REVERSE`; broadcast-by-size lookup may yield multiple same-key entries and therefore relies on post-search linear scan plus `matchBroadcastSize`.
- Study notes: follow the three layers separately: direct folding lookup, lazily built unfold table, and lazily built memory->broadcast table. The comments on `Table2Addr` vs `Table0..4` help decode flag usage.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFoldTables.h`
- Purpose: declares the fold-table entry type and the public query helpers for folding/unfolding/broadcast lookups.
- Important symbols/config: `X86FoldTableEntry` contains `KeyOp`, `DstOp`, and `Flags`, with comparison helpers that make it sortable and searchable by opcode.
- Dependencies: includes `<cstdint>` and `llvm/Support/X86FoldTablesUtils.h` for flag definitions used by the implementation.
- Integration role: this header is the narrow interface used by other x86 backend code to ask “can this opcode fold/unfold/broadcast-fold?”
- Risks: the API exposes raw `Flags`; callers must interpret them consistently. The struct comment notes it is shared by fold and unfold tables, so key/destination meaning depends on context.
- Study notes: read with the `.cpp`; by itself the API is simple, but the meaning of each lookup is clarified only by the construction code there.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFormats.td`
- Purpose: defines the foundational TableGen enums/classes that encode x86 instruction format, immediates, FP form, execution domain, prefixes, maps, encodings, and TSFlags layout.
- Important symbols/config: `Format`, `ImmType`, `FPFormat`, `Domain`, `CD8VForm`, `Prefix`, `Map`, `Encoding`, `OperandSize`, `AddressSize`, `ExplicitOpPrefix`, and especially `class X86Inst`, which maps all of these into `TSFlags` bits.
- Dependencies: this is a base-definition file consumed by many other `.td` files. It does not depend on the target-specific instructions declared later, but they depend on it for `Form`, `OpMap`, `OpEnc`, `hasEVEX_*`, `hasTwoConditionalOps`, etc.
- Integration role: establishes the bit-level metadata contract that later C++ code reads through `TSFlags` helpers, so it is a bridge between TableGen declarations and runtime backend logic.
- Risks: TSFlags bit assignments are brittle and explicitly must stay in sync with `X86BaseInfo.h`; adding new fields changes both TableGen and C++ consumers. `OpPrefix`’s `PS`/`NoPrfx` distinction is intentionally lossy in TSFlags.
- Study notes: treat `X86Inst` as the key artifact. The earlier enum definitions matter mainly because they feed the final `TSFlags` packing at the bottom.

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFragments.td`
- Purpose: defines reusable SelectionDAG type profiles, SDNodes, PatFrags, complex address patterns, condition-code leaves, immediate predicates, load fragments, and FP-stack helper fragments for the x86 backend.
- Important symbols/config: notable nodes here include `X86ccmp`, `X86ctest`, `X86brcond`, `X86retglue`, `X86call`, `X86NoTrackCall`, `X86tcret`, `X86fld`/`X86fst`/`X86fild`/`X86fist`, plus matching fragments like `X86ctestpat`, `loadi*`, `sextload*`, `zextload*`, `def32`, and the `X86_COND_*` leaves.
- Dependencies: this file underpins many `.td` instruction files in the manifest; it references target hooks/predicates like `selectAddr`, `shouldAvoidImmediateInstFormsForSize`, `checkTCRetEnoughRegs`, and x86-specific `X86ISD::*` DAG opcodes.
- Integration role: acts as the shared pattern vocabulary for instruction selection. Many later instruction defs match these nodes/fragments rather than raw generic DAG shapes.
- Risks: some fragments encode backend policy, not just syntax, such as load-promotion legality, immediate-size heuristics, or one-use/two-use constraints. Those policies can silently change matching coverage if edited.
- Study notes: use this as the glossary for the other `.td` files. When a later file references `X86ctestpat`, `i64immSExt32_su`, `loadi32`, or `X86fp_to_i32mem`, the semantics live here.
