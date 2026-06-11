## `sources/llvm-project/llvm/test/TableGen/math.td`
Purpose: regression test for TableGen integer math and shift operators, including success cases and guarded diagnostics. Important symbols are `Int<int value>`, records like `v1025`, `v950`, and `#ifdef ERROR*` cases covering divide-by-zero, `INT64_MIN / -1`, invalid `!logtwo`, and out-of-bounds `!shl/!sra/!srl`; it integrates at core expression-evaluator level via `llvm-tblgen` plus `FileCheck`. Risks/study notes: this file encodes exact constant-folding behavior, integer truncation for `!div`, variadic `!add/!or/!and`, and shift bound rules, so evaluator changes can silently break many language features.

## `sources/llvm-project/llvm/test/TableGen/multiple-type-casts-patfrags.td`
Purpose: checks pattern emission when one intrinsic returns multiple typed results and patterns explicitly cast result tuples. Key symbols are `GPR`, `int_foo`, `INSTR_FOO_I16_I32`, `INSTR_FOO_I32_I16`, and two `Pat<...>` rules; dependencies are `llvm/Target/Target.td` and `GlobalISelEmitterCommon.td`, with both SelectionDAG and GlobalISel backends exercised. Risks/study notes: multi-result type ordering is easy to mishandle, and this test locks down both generated matcher structure and opcode selection for mixed `i16/i32` result tuples.

## `sources/llvm-project/llvm/test/TableGen/name-resolution-consistency.td`
Purpose: validates `NAME` resolution across nested `multiclass`, `defm`, and inheritance contexts. Important symbols are multiclasses `A`, `B`, `D`, class `C`, and generated names like `B0ba` and `xB0cz`; integration is the basic record builder and name resolver. Risks/study notes: the test is about consistency, not just final names, and protects against subtle scope regressions where `NAME` could resolve to the wrong expansion frame.

## `sources/llvm-project/llvm/test/TableGen/named-arguments.td`
Purpose: exercises named template arguments for classes, multiclasses, and anonymous subroutine-style class instantiations. Key symbols are `TestClass`, `TestMultiClass`, `TestSubroutine`, plus eight success cases and eight error cases for unknown names, invalid identifiers, positional-after-named ordering, `?` values, and duplicate bindings; integration is argument parsing and template substitution. Risks/study notes: this file proves named arguments preserve defaults and order independence while still enforcing single-assignment and early type/name validation.

## `sources/llvm-project/llvm/test/TableGen/nested-comment.td`
Purpose: lexer/parser smoke test for nested-looking comment text that must still parse correctly as a normal block comment. Visible implementation is minimal (`def X;` after a complicated comment); integration is strictly tokenization. Risks/study notes: protects against comment-state bugs where internal `/*`-like text could confuse termination.

## `sources/llvm-project/llvm/test/TableGen/nested_ifdef.inc`
Purpose: include fragment defining nested preprocessor regions. Important content is outer include guard `NESTED_IFDEF`, unconditional `def foo;`, and nested `#ifndef HAHA` producing `def haha;`; it integrates with include/preprocessor state stacking. Risks/study notes: used to ensure nested conditions survive inclusion and macro scopes behave predictably.

## `sources/llvm-project/llvm/test/TableGen/nested_ifdef2.inc`
Purpose: second include fragment that itself includes `nested_ifdef.inc` under its own guard. Important content is guard `NESTED_IFDEF2`, transitive include, and `def bar;`; integration role is validating nested includes plus guard interaction. Risks/study notes: this is the reproducer for duplicate-include avoidance and correct guard propagation.

## `sources/llvm-project/llvm/test/TableGen/nested_ifdef_main.td`
Purpose: top-level integration test for the two nested-ifdef include fragments. It includes both `.inc` files and checks presence of `bar`, `foo`, `haha`, and local `zoo`; integration is end-to-end preprocessor/include handling under `-I %p`. Risks/study notes: verifies that including the guarded file both directly and transitively does not suppress valid definitions or duplicate them.

## `sources/llvm-project/llvm/test/TableGen/nul-char.td`
Purpose: validates that NUL bytes are rejected even when injected into source through preprocessing (`tr '@' '\0'`). Important configuration is the RUN pipeline that rewrites the file to `%t`, and `ERROR1` checks for repeated “treated as space” diagnostics plus a downstream parse error; integration is lexical input validation. Risks/study notes: this is a hardening test against embedded-NUL handling, including behavior inside comments and tokens.

## `sources/llvm-project/llvm/test/TableGen/paste-reserved.td`
Purpose: checks that token pasting with reserved words fails cleanly. Key symbols are `list1`, `list_paste`, and `name_paste#in`; integration is `#` token concatenation and parser keyword handling. Risks/study notes: protects against accidental creation of reserved identifiers via paste, both in values and record names.

## `sources/llvm-project/llvm/test/TableGen/pr8330.td`
Purpose: regression test for bit-slice composition and use of computed `bits<8>` values through multiclass instantiation. Important symbols are `Or4`, `Whatever`, `Whatev`, multiclasses `X`/`Y`, and the checked value of `bfoo.W`; integration is bit extraction/order plus multiclass expansion. Risks/study notes: this locks down bit ordering in aggregate literals, a common source of off-by-one or reversed-bit regressions.

## `sources/llvm-project/llvm/test/TableGen/predicate-patfags.td`
Purpose: verifies predicates on `PatFrag`/`PatFrags` with multiple pattern trees for both custom C++ predicates and builtin `HasOneUse`. Key symbols are `TGTmul24`, `TGTmul24_oneuse`, `G_TGT_MUL24`, `GINodeEquiv`, and `inst_mad24`; dependencies are target/global-isel support includes. Risks/study notes: matcher generators must duplicate predicate enforcement across intrinsic and node alternatives, and this test checks both emitted opcode checks and predicate lowering paths.

## `sources/llvm-project/llvm/test/TableGen/prep-diag1.td`
Purpose: diagnostic coverage for malformed `#define` and `#ifdef` lines plus duplicate macro warnings. Important configuration is `DIAG1`, `DIAG2`, and `DIAG4` RUN modes, with checks that trailing non-comment text after directives is rejected. Risks/study notes: this protects directive-line parsing even when the surrounding conditional would normally be skipped.

## `sources/llvm-project/llvm/test/TableGen/prep-diag10.td`
Purpose: ensures unmatched conditional regions at EOF report both the EOF error and source location of the outstanding control. Visible structure is an `#ifdef DISABLED` followed by `#else` and EOF. Risks/study notes: this is a minimal control-stack underflow reproducer for diagnostics quality.

## `sources/llvm-project/llvm/test/TableGen/prep-diag11-include.inc`
Purpose: include fragment that opens `#ifdef ENABLED` and never closes it. Integration role is to force EOF-unmatched-`#endif` handling across file boundaries when included from another file. Risks/study notes: specifically tests preprocessor stack continuity across include files.

## `sources/llvm-project/llvm/test/TableGen/prep-diag11.td`
Purpose: top-level reproducer for unmatched `#ifdef` originating in an included file. It enters an `#else` arm, defines `ENABLED`, then includes `prep-diag11-include.inc`; integration is include-aware diagnostic attribution. Risks/study notes: parser must preserve “latest control is here” context across parent/child files.

## `sources/llvm-project/llvm/test/TableGen/prep-diag12-include.inc`
Purpose: include fragment with `#ifdef ENABLED` followed by `#else` and EOF. It is slightly different from diag11 because the unmatched state includes a consumed `#else`. Risks/study notes: exercises a second include-boundary EOF path.

## `sources/llvm-project/llvm/test/TableGen/prep-diag12.td`
Purpose: parent file for the `prep-diag12-include.inc` unmatched-control case. It mirrors diag11 structure and checks the same EOF/latest-control diagnostics. Risks/study notes: confirms the control stack remains valid when the include ends inside an `#else` branch.

## `sources/llvm-project/llvm/test/TableGen/prep-diag13.td`
Purpose: proves that `#else`/`#endif` text inside a block comment does not satisfy an open preprocessor region. Visible structure is `#ifdef DISABLED` followed by a commented-out `#else/#endif`. Risks/study notes: lexer and preprocessor must not let comment contents mutate directive nesting.

## `sources/llvm-project/llvm/test/TableGen/prep-diag14.td`
Purpose: same class of EOF-unmatched test as diag13, but with a line comment containing `#endif`. Integration is line-comment stripping before directive recognition. Risks/study notes: prevents false closure of conditionals from commented directives.

## `sources/llvm-project/llvm/test/TableGen/prep-diag2.td`
Purpose: checks malformed `#else` lines with extra non-comment tokens. The test intentionally places a bad `#else/* ... */class C;` inside a branch so the parser must diagnose it regardless of macro state. Risks/study notes: ensures directive syntax validation is not skipped just because the region may be inactive.

## `sources/llvm-project/llvm/test/TableGen/prep-diag3.td`
Purpose: diagnostic coverage for malformed `#endif` lines with trailing non-comment text. Important content is a crafted `#endif/* !DIAG2 */class C;` sequence. Risks/study notes: this catches parser confusion around comment boundaries adjacent to directives.

## `sources/llvm-project/llvm/test/TableGen/prep-diag4.td`
Purpose: validates double-`#else` detection and prior-location notes. It is a minimal conditional stack test with `#ifdef`, `#else`, second `#else`, `#endif`. Risks/study notes: protects control-state bookkeeping and diagnostic pointing.

## `sources/llvm-project/llvm/test/TableGen/prep-diag5.td`
Purpose: checks `#else` without a matching opener. The file is intentionally malformed from the first line. Risks/study notes: basic preprocessor stack sanity test.

## `sources/llvm-project/llvm/test/TableGen/prep-diag6.td`
Purpose: ensures `#ifdef` without a macro name is rejected. The remaining `#else/#endif` lines keep the file structurally noisy but the key behavior is missing-identifier detection. Risks/study notes: protects directive argument parsing.

## `sources/llvm-project/llvm/test/TableGen/prep-diag7.td`
Purpose: validates standalone `#endif` rejection. It is a one-token control-stack underflow test. Risks/study notes: useful as a fast parser smoke test for unmatched closers.

## `sources/llvm-project/llvm/test/TableGen/prep-diag8.td`
Purpose: checks `#define` without a macro name. The trailing `#endif` is secondary noise; the primary integration point is directive argument parsing. Risks/study notes: catches empty-macro acceptance bugs.

## `sources/llvm-project/llvm/test/TableGen/prep-diag9.td`
Purpose: unmatched `#ifdef` at EOF without any `#else`. Checks both the EOF error and “latest preprocessor control is here” note. Risks/study notes: base case for EOF stack diagnostics.

## `sources/llvm-project/llvm/test/TableGen/prep-ifndef-diag-1.td`
Purpose: negative test for `#ifndef` missing a valid macro identifier. Visible bad input is `#ifndef 1`. Risks/study notes: complements the `#ifdef` diagnostics with the inverse directive.

## `sources/llvm-project/llvm/test/TableGen/prep-ifndef-diag-2.td`
Purpose: verifies `#ifndef` rejects trailing non-comment tokens after the macro name. The malformed input is `#ifndef MACRO 42`. Risks/study notes: keeps `#ifndef` syntax aligned with the other directive parsers.

## `sources/llvm-project/llvm/test/TableGen/prep-ifndef.td`
Purpose: positive test for `#ifndef`/`#else` behavior under presence or absence of `-DMACRO`. It conditionally emits `def nomacro;` or `def macro;`; integration is standard conditional preprocessing. Risks/study notes: simple but important correctness anchor amid many diagnostic-focused files.

## `sources/llvm-project/llvm/test/TableGen/prep-region-include.inc`
Purpose: include fragment used by region-processing tests to exercise conditional parsing inside included files and macro definitions at EOF. Important content is `#ifdef ENABLED4`, mutually exclusive defs, and `#define ENABLED5` placed at file end. Risks/study notes: stresses include parsing where the last token also mutates macro state.

## `sources/llvm-project/llvm/test/TableGen/prep-region-processing.td`
Purpose: comprehensive stress test for preprocessing of disabled regions, nested conditionals, comments, includes, nonexistent includes in disabled blocks, and invalid TD text in skipped regions. Important configuration includes `ENABLED1..5`, `DISABLED*`, the include of `prep-region-include.inc`, and many `CHECK-NOT`/`CHECK` expectations for surviving defs. Risks/study notes: this is the broadest parser/preprocessor integration test here, especially around skipping semantics, nested-depth bookkeeping, and ensuring disabled regions do not trigger irrelevant lexical/include failures.

## `sources/llvm-project/llvm/test/TableGen/pset-enum.td`
Purpose: validates register-pressure-set enum emission, including optional namespace wrapping. Dependency is `reg-with-subregs-common.td`; important configuration is `-gen-register-info` with and without `-DUSE_NAMESPACE`. Risks/study notes: generator output shape matters for downstream C++ compilation, so enum names and namespace boundaries are locked down.

## `sources/llvm-project/llvm/test/TableGen/pseudo-inst-expansion.td`
Purpose: checks pseudo-instruction lowering metadata generation, specifically expansion of a pseudo into a real instruction with an immediate sysreg encoding. Key symbols are `SysReg`, `Pseudo`, `INSTR`, `PSEUDO`, and `PseudoInstExpansion<(INSTR GPR:$rd, SR.Encoding)>`; dependency is `llvm/Target/Target.td`. Risks/study notes: confirms constant materialization into `MCOperand::createImm(3855)`, so changes in bit encoding or pseudo-expansion emission would be caught.

## `sources/llvm-project/llvm/test/TableGen/range-lists.td`
Purpose: tests range syntax in bit slices, list slices, and `foreach`, including deprecated hyphen syntax and newer `...`. Important symbols are records like `bit_range_hyphen`, `list_range_dotdotdot`, and generated `eachrec#i#j`; integration is parser support for range pieces plus evaluator behavior. Risks/study notes: this locks down syntax compatibility and equivalence between old and new range spellings.

## `sources/llvm-project/llvm/test/TableGen/range-op-fail.td`
Purpose: negative test suite for `!range` argument validation. Important configuration is one RUN block per `ERR_*` macro covering wrong arity, wrong argument category (`list` vs `int`), unexpected types, and empty argument lists. Risks/study notes: guards the overload resolver and produces precise diagnostics with source columns.

## `sources/llvm-project/llvm/test/TableGen/range-op.td`
Purpose: positive coverage for all supported `!range` forms: `!range(n)`, `!range(m,n)`, `!range(m,n,s)`, list-based index generation, empty cases, and nested dynamic use via `!foreach`. Important symbols are `idxs8`, `negative_step`, `rn`, `rm`, and `rl`. Risks/study notes: documents half-open interval semantics and how sign of `step` interacts with emptiness.

## `sources/llvm-project/llvm/test/TableGen/rc-weight-override.td`
Purpose: checks register-class weight overrides in generated register-info tables. Dependency is `reg-with-subregs-common.td`; important symbols are `GPR_64_W0`, `GPR_64_W1`, and `GPR_64_W8` with explicit `let Weight`. Risks/study notes: this locks down emitted `RCWeightTable` values and default-vs-override behavior for allocator heuristics.

## `sources/llvm-project/llvm/test/TableGen/regunit-intervals-impossible.td`
Purpose: negative test for `RegistersAreIntervals = 1` when regunit renumbering cannot make all composite registers contiguous. Key symbols are `R1_R2` and conflicting `R1_R3`; dependency is `llvm/Target/Target.td` with `-gen-register-info`. Risks/study notes: captures a structural impossibility case, so allocator/generator code must reject rather than emit inconsistent interval metadata.

## `sources/llvm-project/llvm/test/TableGen/regunit-intervals.td`
Purpose: positive test for regunit interval generation and renumbering under `RegistersAreIntervals = 1`. Important symbols are simple registers `R0..R7`, composites `R0_R1`, `R2_R3`, `R4_R6`, `R5_R7`, and register classes `GPR32`/`GPR64`. Risks/study notes: proves the algorithm may renumber units to restore contiguity and checks the exact emitted interval table.

## `sources/llvm-project/llvm/test/TableGen/repr.td`
Purpose: validates `!repr` stringification of dags, integers, bits, list expressions, and full records. Important symbols are `PrintString`, multiclass `Multi`, and cases `case_01` through `case_06`, including contrast with `!cast<string>(case_04)`. Risks/study notes: useful for understanding debugging/serialization behavior because `!repr(record)` emits a full record dump, not just the record name.

## `sources/llvm-project/llvm/test/TableGen/riscv-target-def.td`
Purpose: end-to-end test for `-gen-riscv-target-def` output covering supported extensions, experimental extensions, implied extensions, profiles, processor macros, and extension bitmasks. Important symbols include `RISCVExtension`, `RISCVExperimentalExtension`, `RISCVProfile`, `RISCVProcessorModel`, concrete features like `FeatureStdExtI/F/Zicsr/Zifencei/Zidummy`, profiles, processor defs, and duplicate negative-directive error under `DUPLICATE`. Risks/study notes: this is generator-contract coverage for ABI-/subtarget-relevant tables; naming, version ordering, implied-feature relationships, and directive collision diagnostics all matter downstream.

## `sources/llvm-project/llvm/test/TableGen/searchabletables-intrinsic.td`
Purpose: verifies searchable-table generation keyed by `Intrinsic` values, including generic and target-prefixed intrinsics. Important symbols are `Table<Intrinsic intr, int payload>`, `SearchableFields = ["Intr"]`, several intrinsic defs, and the expected ordering of the generated lookup index. Risks/study notes: integration depends on `SearchableTable.td` and intrinsic enum ordering; this test ensures table sort order matches enum semantics, not insertion order.

## `sources/llvm-project/llvm/test/TableGen/self-reference-recursion.td`
Purpose: negative test for forbidden recursive self-reference through field access. `class A<string self>` defines `x = !cast<A>(self).x`, and `def A0 : A<"A0">;` must error. Risks/study notes: distinguishes legal self-casting patterns from infinite evaluation cycles.

## `sources/llvm-project/llvm/test/TableGen/self-reference-typeerror.td`
Purpose: negative test for direct self-reference used as a typed template argument before the superclass relationship exists. `class Cl<Cl rec>` and `def Rec0 : Cl<Rec0>;` trigger a template-argument value/type error rather than recursive resolution. Risks/study notes: demonstrates that plain self names and `!cast` have materially different timing semantics.

## `sources/llvm-project/llvm/test/TableGen/self-reference.td`
Purpose: broad positive suite for legal self-reference forms in defs, classes, multiclasses, and anonymous records. Important symbols are classes `A` through `G`, records like `A0`, `B0`, `C0`, `E0`, `F0`, and anonymous records generated in `foreach` and `defm`; integration is late resolution of self names and type establishment. Risks/study notes: this is the main guide to where self-reference is intentionally supported, especially via `!cast<type>("SelfName")` during superclass construction.

## `sources/llvm-project/llvm/test/TableGen/simplify-patfrag.td`
Purpose: checks that a `PatFrags` with multiple alternatives is simplified into working SelectionDAG patterns, and that `GISelShouldIgnore` does not suppress the DAG isel emitter. Important symbols are target `Demo`, register class `GPR`, instruction `i2f`, node `specialconvert`, and fragment `anyconvert`. Risks/study notes: matcher emission must retain both `bitconvert` and target-specific alternatives; the `IGNORE` mode protects against cross-emitter flag leakage.

## `sources/llvm-project/llvm/test/TableGen/size.td`
Purpose: validates `!size` on lists, dags, and strings. Important symbols are classes `A`, `B`, `D`, `S`, helper `op`, and records `A1/A2`, `D0..D4`, `S0..S4`; integration is core evaluator behavior across heterogeneous types. Risks/study notes: for dags, `!size` counts operands, not operator name, and the examples make that interpretation explicit.

## `sources/llvm-project/llvm/test/TableGen/sort.td`
Purpose: tests `!sort` on strings, ints, and records keyed by string/int expressions, plus failure cases. Important symbols are `Thing`, `Things`, records `idempotent`, `key_expr`, `sorted`, and error modes for non-list input and unsupported key type. Risks/study notes: the file documents stable-sort behavior and that the key expression must resolve to `int` or `string`, not a record.

## `sources/llvm-project/llvm/test/TableGen/spurious-semi.td`
Purpose: checks recovery and messaging when class/def/multiclass bodies incorrectly end with an extra semicolon after `}`. Success path shows normal forms; `ERROR1` expects warnings/errors with “Semicolon ignored”. Risks/study notes: this is parser UX coverage rather than semantics, but it stabilizes a common authoring mistake.

## `sources/llvm-project/llvm/test/TableGen/strconcat.td`
Purpose: validates `!strconcat` with two and multiple arguments, plus adjacent string literal concatenation. Important symbols are class `Y` and `def Z : Y<"fu">;`. Risks/study notes: explicitly states that multi-arg `!strconcat` is equivalent to nested calls and that plain string literals concatenate lexically like C.

## `sources/llvm-project/llvm/test/TableGen/string_ops.td`
Purpose: tests case-conversion builtins `!tolower` and `!toupper`. Important symbols are `ToLower`, `ToUpper`, and six simple defs verifying mixed-case normalization. Risks/study notes: narrow evaluator coverage, but good canonical examples for string builtins.

## `sources/llvm-project/llvm/test/TableGen/submulticlass-leteq.td`
Purpose: regression test for `let` assignments in sub-multiclasses when comparing negative integers to `bits<8>`. Important symbols are `C`, multiclasses `M0`, `M1`, `M2_0`, `M2_1`, and defs `X0`/`X1`; the distinction is `!eq(Val, !cast<bits<8>>(-1))` versus `!eq(Val, -1)`. Risks/study notes: it demonstrates that explicit casting changes comparison semantics and prevents accidental signed/bitvector conflation.

## `sources/llvm-project/llvm/test/TableGen/submulticlass-typecheck.td`
Purpose: negative test for type mismatch propagation through multiclass inheritance. `multiclass C<bits<4> op> : B<op>;` forwards a `bits<4>` actual into `B<bits<8> op>`, and the error points at `C::op`. Risks/study notes: useful for understanding where template type errors are attributed in nested multiclass stacks.

## `sources/llvm-project/llvm/test/TableGen/subst.td`
Purpose: positive coverage for `!subst` on strings and records. Important symbols are `Honorific`, `Name`, `AName`, placeholder record `TVAR`, and defs like `JohnSmith`; integration is template-time substitution inside inherited class arguments. Risks/study notes: the file shows string substitution can be nested and that record-valued substitution can replace one record reference (`TVAR`) with another (`Mr`).

## `sources/llvm-project/llvm/test/TableGen/subst2.td`
Purpose: regression test for non-recursive substitution behavior. `Text` performs `!subst("NORECURSE","foo", text)` and then `!subst("RECURSE","RECURSE", ...)`, yielding `RECURSE foo` rather than repeated expansion. Risks/study notes: documents that `!subst` is direct replacement, not a recursive rewrite system.

## `sources/llvm-project/llvm/test/TableGen/substr.td`
Purpose: exercises `!substr` over full slices, bounded slices, empty results, computed indices, and error handling. Important symbols are `claim`, records `Rec1..Rec4`, class `C`, and `ERROR1` cases for bad types, out-of-range start, and negative length. Risks/study notes: this file is the best visible specification for substring bounds behavior, especially clamping long lengths but rejecting invalid starts and negative sizes.

## `sources/llvm-project/llvm/test/TableGen/target-mem-intrinsic-attrs.td`
Purpose: checks intrinsic attribute generation for fine-grained target memory effects in `-gen-intrinsic-impl`. Dependencies are `llvm/IR/Intrinsics.td` and memory-effect markers like `IntrRead<[TargetMem0]>`; key symbols are six `int_aarch64_*` intrinsic defs and the checked `MemoryEffects::createFromIntValue(...)` outputs. Risks/study notes: these tables directly affect optimizer alias/modref reasoning, so exact effect-bit encoding is ABI/tooling-relevant.

## `sources/llvm-project/llvm/test/TableGen/target-specialized-pseudos.td`
Purpose: validates target overrides for standard pseudoinstructions using pointer-like register classes, plus missing-override, duplicate-override, and non-pseudo misuse diagnostics. Important symbols are `TargetSpecializedStandardPseudoInstruction<...>`, `RemapAllTargetPseudoPointerOperands<XRegs>`, `MY_LOAD_STACK_GUARD`, `PREALLOCATED_ARG`, `PATCHABLE_EVENT_CALL`, `PATCHABLE_TYPED_EVENT_CALL`, and `MY_MOV`; dependency is `llvm/Target/Target.td` with `-gen-instr-info`. Risks/study notes: this is a generator contract test for how target-specific pseudo overrides become opcodes/descriptors, and the pointer-like operand remapping rules are easy to break.

## `sources/llvm-project/llvm/test/TableGen/template-arg-dependency.td`
Purpose: checks default template arguments depending on earlier arguments and on other defaults. `class A<int a, int b = !add(a,1), int sum = !add(a,b)>` and `def A0 : A<1>;` should produce `ret = 3`. Risks/study notes: locks down left-to-right default evaluation order.

## `sources/llvm-project/llvm/test/TableGen/template-args.td`
Purpose: broad coverage for required template arguments, type checking, implicit casts into `bits<8>`, anonymous class instantiations, multiclass arguments, and several diagnostic cases. Important symbols are `Class1`, `Class2`, `MC1`, `MC2`, and `ERROR1..11` covering type mismatches, missing commas, omitted required args, and multiple bad args in one instantiation. Risks/study notes: this file effectively specifies the template argument checker’s user-facing behavior and error attribution.

## `sources/llvm-project/llvm/test/TableGen/true-false.td`
Purpose: validates boolean literals and boolean operators in fields, `if`, `!if`, `!cond`, `!xor`, bit lists, and short-circuit behavior. Important symbols are `otherwise`, `do_it`, records `rec1..rec8`, and class `Foo` with deliberately unsafe `!head/!tail` on empty lists guarded by short-circuiting. Risks/study notes: beyond literals, the key protection is that `!and`/`!or` do not eagerly evaluate dead operands.

## `sources/llvm-project/llvm/test/TableGen/unsetop.td`
Purpose: tests the unset operator `?` inside dags and behavior of `!con` when concatenating dags with unset or named operators. Important symbols are `op`, `otherop`, and fields `undefNeither`, `undefBoth`, `namedBoth`, plus `ERROR` mismatch on different concrete operators. Risks/study notes: useful for studying how dag operator identity and operand names are preserved or merged during concatenation.

## `sources/llvm-project/llvm/test/TableGen/unterminated-c-comment-include.inc`
Purpose: include fragment that opens a block comment and leaves it unterminated. Integration role is to prove comments may not legally span file boundaries through include stitching. Risks/study notes: this file is inert alone; its entire value is as malformed included input.

## `sources/llvm-project/llvm/test/TableGen/unterminated-c-comment.td`
Purpose: top-level test that including the previous fragment and then closing the comment in the parent file now reports `unterminated comment`. Integration is lexer/include interaction. Risks/study notes: explicitly rejects older permissive behavior where comments could span files.

## `sources/llvm-project/llvm/test/TableGen/unterminated-code-block-include.inc`
Purpose: include fragment that starts a `[{ ...` code block in a template argument and never closes it. Important symbol is `def foo : test<[{ hello world!`. Risks/study notes: analogous to the comment case, but for TableGen code blocks.

## `sources/llvm-project/llvm/test/TableGen/unterminated-code-block.td`
Purpose: parent file for the unterminated code-block diagnostic. It includes the malformed fragment and attempts to close the code block in the parent, which should still error. Risks/study notes: confirms code block lexing also cannot span includes.

## `sources/llvm-project/llvm/test/TableGen/usevalname.td`
Purpose: checks that named dag operators/operands such as `shufp:$src3` survive through multiclass expansion and pattern storage. Important symbols are `Instr`, `Reg`, `VR128`, `shufp`, and multiclass `shuffle<Reg RC>`. Risks/study notes: protects value-name preservation in generated patterns, which downstream matchers rely on for operand binding.

## `sources/llvm-project/llvm/test/TableGen/warn-unused-template-arg.td`
Purpose: verifies warnings for unused class and multiclass template parameters, and suppression via `--no-warn-on-unused-template-args`. Important symbols are `UnusedClassArg`, `UnusedMultiClassArg`, and `NoWarning`; integration is semantic analysis plus source-range diagnostics. Risks/study notes: stabilizes quality-of-life warnings without flagging actually consumed parameters.
