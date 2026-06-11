## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-parsing.td`
Purpose: broad parser/AST smoke test for `-gen-global-isel-combiner` with `-gicombiner-stop-after-parse`, covering `GICombineRule`, `GICombinePatFrag`, `GIDefMatchData`, `GITypeOf`, `MIFlags`, intrinsics, variadics, and `combine` shorthand; dependencies are `Target.td`, `Combine.td`, and `test-intrinsics.td`. Integration role is to lock the printed internal rule form (`MatchPats`, `ApplyPats`, operand tables, permutations); main risks are root/operand binding mistakes, permutation explosion in patfrag alternatives, and silent parser regressions across rarely used syntax.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/type-inference.td`
Purpose: checks combiner type inference debug output under `-gicombiner-debug-typeinfer`, especially equivalence-class formation across defs, immediates, temp regs, and variadic outs. Integration role is validating inference before emission; study the `Final Type Equivalence Classes` and `INFER:` lines, since the main risks are wrong preference for def types and missing propagation into synthesized apply temps.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/typeof-errors.td`
Purpose: negative coverage for malformed or unsupported `GITypeOf` usage, including bad syntax, unknown operands, use in `match`, use inside patfrags, inference conflicts, apply-only temps, and variadic packs. Integration role is diagnostic stability for the combiner parser/type system; the key risk is turning hard failures into misparsed patterns or producing unclear errors for unsupported special types.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/variadic-errors.td`
Purpose: negative tests for `GIVariadic` rules: must be last, cannot define outputs, must have consistent bounds, unique names, and only appear on variadic instructions, not patfrags. Integration role is enforcing parser/type invariants around variadic packs; risks are accepting ambiguous operand packing or reporting conflicts too late.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/ContextlessPredicates.td`
Purpose: verifies a PatFrag with `GISelPredicateCode` but no recorded-operand dependence emits `GIM_CheckCxxInsnPredicate` correctly in both optimized and non-optimized match tables. Important symbols are `test_atomic_op_frag`, `IsAtomic`, and `MemoryVT`; risk is optimizer reordering/compacting checks in a way that loses the predicate or its atomic memory preconditions.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/CustomPredicate.td`
Purpose: exercises predicate enumeration and emitted matcher code for MI PatFrag predicates across commutative and non-commutative shapes, including multi-alternative `PatFrags`. Important symbols are `or_oneuse`, `and_or_pat`, `mul_pat`, `sub3_pat`, `patfrags_test_pat`, and `PredicateCodeUsesOperands`; risks are missing enum cases, broken operand recording under commutation, or dropped predicate checks in generated tables.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/DefaultOpsGlobalISel.td`
Purpose: tests `OperandWithDefaultOps` combined with GI complex operand matchers/renderers, including omitted defaults, explicit overrides, swapped operand order, nested non-root instructions, and repeated reuse. Important symbols are `omod`, `clamp`, `src_mods`, `gi_Select*` matchers, and instructions like `FFOO`, `FLOMP`, `FLAMP`, `FEEPLE`, `FMAX`; risks are wrong default insertion order, default leakage into non-default contexts, and bad renderer-to-suboperand indexing.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Flags.td`
Purpose: checks propagation of `GISelFlags`, specifically `GIIgnoreCopies`, from whole patterns and nested PatFrags into emitted matcher opcodes like `GIM_RecordInsnIgnoreCopies` and `GIM_CheckIsSameOperandIgnoreCopies`. Integration role is preserving copy-skipping semantics through nested match trees; risk is inheriting the flag too broadly or failing to clear it when a child PatFrag sets it back to zero.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/GlobalISelEmitter.td`
Purpose: large end-to-end golden test for `-gen-global-isel`, covering selector boilerplate, type-object emission, feature bitsets, complex matchers, custom renderers, defaults, intrinsics, loads, leaf predicates, COPY_TO_REGCLASS, pointer typing, commutativity, and match-table optimization. Integration role is umbrella coverage for the emitter and optimizer; the main study targets are the emitted helper tables/functions and the per-rule `GIM_*`/`GIR_*` sequences, because regressions here usually surface as wrong opcode grouping, feature gating, operand tying, or renderer plumbing.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/HwModes.td`
Purpose: verifies that `HwMode`-dependent `ValueTypeByHwMode`, `RegInfoByHwMode`, and pointer types generate distinct feature bitsets and duplicated load rules for 32-bit vs 64-bit modes. Integration role is ensuring mode selection is encoded as normal GlobalISel features; risks are inverted mode predicates, mixed pointer sizes, or sharing LLT objects incorrectly across modes.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizer.td`
Purpose: targeted optimizer test for prefix hoisting, specifically whether `GIM_CheckPointerToAny` is merged only when input/output sizes and regclasses are compatible. `LOAD8/LOAD32` must stay split while `LOAD16/LOAD16Imm` can share a header; risk is invalid hoisting that changes matcher meaning or prevents later fold-specific checks.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerInvalidHoisting.td`
Purpose: regression that forbids hoisting a `GIM_CheckCxxInsnPredicate` out of branches when the predicate depends on recorded operands that differ per PatFrag alternative. Important symbols are `ThreeOpFrag`, `ptradd_commutative`, and `PredicateCodeUsesOperands`; risk is optimizer deduplicating structurally similar branches while changing predicate inputs.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerRecursion.td`
Purpose: stresses recursive optimizer grouping over eight related load patterns split by element type, address form, and regclass. Integration role is confirming the optimizer keeps recursing into subgroups (`SwitchType`, shared load checks, then branch-specific RC/pointer checks); risk is suboptimal grouping or merging across incompatible regclasses.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand-invalid.td`
Purpose: ensures same-operand checks stay on the right specialized branches when generic `select` and nested `setcc+sub` forms coexist. The critical checks are `GIM_CheckIsSameOperand` against the folded `G_SUB` operand and distinct `ICMP_EQ`/`ICMP_NE` branches; risk is hoisting equality constraints into a shared header where they do not apply.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand.td`
Purpose: smaller same-operand hoisting regression showing a common header may be shared, but operand-equality checks must remain branch-local because each branch compares against a different recorded operand. Study the absence of `GIM_CheckIsSameOperand` in the shared prefix; risk is optimizer over-hoisting structural constraints.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/OverloadedPtr.td`
Purpose: checks that overloaded pointer types (`iPTR`, `llvm_anyptr_ty`) import into GlobalISel as pointer-class checks rather than fixed LLT equality. Important symbols are `ANYLOAD`, `int_mytarget_anyptr`, and `frag_anyptr`; risk is rejecting overloaded-pointer patterns or emitting `GIM_CheckType` where `GIM_CheckPointerToAny` is required.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/PR39045.td`
Purpose: regression for multiple PatFrag predicates on separate but similar load patterns, ensuring both C++ predicates are emitted and tested. Integration role is protecting predicate collection/dedup logic; risk is one predicate being dropped when pattern bodies overlap.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequence.td`
Purpose: positive coverage for importing `REG_SEQUENCE` as both root and nested instruction, including temp-register construction, subreg immediates, and explicit RC constraints on assembled pieces. Important symbols are `sub0/sub1`, `SUBSOME_INSN`, `SOME_INSN`, and `REG_SEQUENCE`; risks are bad temp ordering, missing subreg operands, or using root-level constrain helpers where per-operand RC constraints are required.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequenceBadSubReg.td`
Purpose: skipped-pattern regression for `REG_SEQUENCE` when the requested subreg index is incompatible with the inferred super-register class. Integration role is importer safety: the pattern must be rejected with a warning instead of crashing on absent subclass information.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/SDNodeXForm-timm.td`
Purpose: tests `SDNodeXForm<timm>` import through `GICustomOperandRenderer` for intrinsic immediate operands, including side-effecting and value-returning intrinsic forms. Important symbols are `shiftl_1`, `gi_shiftl_1`, `SLEEP`, and `FOO`; risk is losing the imm-only requirement or failing to route the operand through the custom renderer.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/SkippedPatterns.td`
Purpose: negative importer test for conflicting reuse of complex suboperand variable names across different complex-pattern operands, with optional suppression via `GISelShouldIgnore`. Integration role is diagnostic quality; risk is silently accepting ambiguous bindings or over-reporting when ignore mode is active.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Subreg.td`
Purpose: broad subregister import suite for `INSERT_SUBREG`, `EXTRACT_SUBREG`, `SUBREG_TO_REG`, complex-pattern suboperand extracts, nested subinstructions, and RC inference across allocatable/unallocatable superclasses. Important symbols are `SRegs/DRegs/ERegs/SuperDRegs`, `gi_complex`, `SOME_INSN*`, and `SUBSOME_INSN*`; main risks are wrong super/sub RC inference, using overly generic constrain helpers, and mishandling subreg renderers on complex operands.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Variadic.td`
Purpose: checks that variadic `G_BUILD_VECTOR` patterns still emit explicit operand-count guards even when per-operand access would otherwise be safe. Integration role is matcher correctness under competing pattern complexity (`AddedComplexity = 1000`); risk is a higher-priority one-element rule incorrectly matching multi-element vectors.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/atomic-store.td`
Purpose: imports an `atomic_store_8` pattern and verifies the generated matcher uses opcode, atomic-ordering, memory-size, value-type, and pointer checks in the right positions. Integration role is store-pattern lowering for atomics; risk is operand-order inversion or treating the pointer operand as a typed scalar instead of pointer-to-any.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/dead-def.td`
Purpose: regression for nested destination instructions where an inner instruction has an extra output that should become a dead temp, not a copied root operand. `I1`/`I2` deliberately share an output name to catch name-based misbinding; risk is propagating the wrong def to the root or forgetting the `Dead` flag.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/frameindex.td`
Purpose: tests `frameindex` import through an SDNode xform both standalone and folded under `ptradd` with a constant offset. Important symbols are `to_tframeindex`, `renderFrameIndex`, and `ADDI`; risks are pointer-typed matching errors, missing folded `G_FRAME_INDEX`/`G_CONSTANT` recognition, or bypassing the custom renderer.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/gisel-physreg-input.td`
Purpose: exercises physical registers in normal operands, nested matched instructions, duplicated physreg copies, and operand-name collisions with physreg names. Important symbols are `SPECIAL`, `R0`, `Special32`, and patterns like `MULM_PHYS`/`MULMR0_PHYS`; risks are missing COPY scaffolding for physregs, duplicating the wrong source, or confusing a named operand with a fixed physreg use.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immAllZeroOne.td`
Purpose: checks specialized matchers for vector immediates that are all zeros or all ones, plus the optimizer’s ability to group their shared headers. Integration role is guarding `GIM_CheckIsBuildVectorAllZeros/AllOnes` emission after `G_BUILD_VECTOR`/`G_BUILD_VECTOR_TRUNC` recognition; risk is missing vector type guards or collapsing the two cases.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-literal-pattern.td`
Purpose: verifies literal matching for immarg intrinsics and for a custom generic instruction with an untyped immediate field, using `GIM_CheckLiteralInt` rather than regular type-based matching. Important symbols are `int_mytarget_sleep`, `G_TGT_CAT`, `TgtCat`, `SLEEP0/1`, and `CAT0/1`; risk is inserting unnecessary type checks on immarg positions or failing literal discrimination on custom opcodes.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg-predicated.td`
Purpose: tests predicated immarg matching with `TImmLeaf`, producing both `GIM_CheckIsImm` and `GIM_CheckImmOperandPredicate`. Integration role is specialized intrinsic-imm validation; risk is treating `timm` like a generic constant and bypassing the operand predicate.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/immarg.td`
Purpose: baseline import for `timm` intrinsic operands into a target instruction with an immediate operand. `SLEEP0` is the positive path and the commented `SLEEP1` notes a FIXME/crash history when trying to map `timm` through a custom operand class; risk is regressing that edge case without a clear diagnostic.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/implicit-defs.td`
Purpose: skipped-pattern diagnostics for patterns that define physical registers or whose source-pattern defs have no use while the destination MI has none. Integration role is importer safety around implicit defs/uses and side effects; risk is accepting semantically unsound patterns.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/input-discard.td`
Purpose: verifies a discarded source-pattern input can still be expressed using `srcvalue` while the selected instruction synthesizes an `IMPLICIT_DEF` for the missing machine operand. Integration role is operand-position preservation when source DAG inputs are ignored; risk is dropping operands incorrectly or failing to materialize placeholder defs.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/int64min.td`
Purpose: regression for matching and rendering the signed 64-bit minimum literal `0x8000000000000000`. `ANDI` must use full-width constant encodings in both matcher and renderer; risk is sign/overflow mishandling or accidental narrowing to 32-bit paths.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/metadata-operand.td`
Purpose: checks that metadata operands matched via `srcvalue` do not get LLT/type checks while pointer and value operands still do. Important symbols are `int_tgt_metadata_intrinsic`, `metadata_intrin_pat`, and `LOAD`; risk is treating metadata as a typed machine value and generating invalid operand checks.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/multiple-output-discard.td`
Purpose: extends output-discard coverage to the case where the destination MI has more defs than the source pattern, requiring synthesized dead temps for the surplus outputs. Important symbols are `THREE_OUTS`, `two_out`, and `G_TWO_OUT`; risk is incorrect def-count accounting or missing `Define|Dead` flags on the extra temp registers.
