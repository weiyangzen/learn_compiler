## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/skipped-nodes.td`
Negative/compatibility test for `-gen-sd-node-info`. Key defs are malformed `SDNode` names (`bad_name_*`), conflicting duplicates (`node_*`), and compatible duplicates (`compat_*`); it depends on `llvm/Target/Target.td` and verifies warning emission/suppression plus final generated enum/name/descriptor tables. Main risk covered is emitter drift in enum-name parsing, duplicate-description merging, and `-warn-on-skipped-nodes` behavior.

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/trivial-node.td`
Minimal positive SDNodeInfoEmitter test. `my_noop` under `MyTarget` checks that `-gen-sd-node-info` emits the target namespace enum, opcode-end constant, name storage, dummy VT/constraint tables, and one `SDNodeDesc`; dependency is `llvm/Target/Target.td`. It serves as a baseline for generated SD node metadata layout.

## `sources/llvm-project/llvm/test/TableGen/SchedModelError.td`
Negative `-gen-subtarget` test for schedule completeness. `TestInst`, `TestSchedModel` with `CompleteModel = 1`, and `TestProcessor` ensure tblgen diagnoses missing scheduling data for an instruction when a machine model claims completeness; dependency is `llvm/Target/Target.td`. Risk covered is silent acceptance of incomplete scheduling models.

## `sources/llvm-project/llvm/test/TableGen/SetTheory.td`
Exhaustive functional test for the primitive `SetTheory` evaluator used by `-print-sets`. It defines `Set<dag>` plus operator records (`add`, `sub`, `and`, `shl`, `trunc`, `rotl`, `rotr`, `decimate`, `sequence`, `interleave`) and checks ordering, deduplication, flattening, and rotation semantics. Integration role is validating TableGen’s DAG-based set algebra, especially order-sensitive transformations.

## `sources/llvm-project/llvm/test/TableGen/SiblingForeach.td`
Parser/evaluator test for sibling and nested `foreach` scopes in record generation. `Set<int i,j,k>` plus nested loops generate many defs whose resolved fields prove iterator capture and sibling ordering are correct. It primarily guards scope leakage and name-substitution bugs in top-level foreach expansion.

## `sources/llvm-project/llvm/test/TableGen/Slice.td`
Regression test for list slicing/indexing inside multiclasses and `!if`/`!tail` logic. `scalar`, `vscalar`, and combined `myscalar` consume `patterns[0]`/`patterns[1]` to build `NOT` variants, verifying that pattern selection survives template composition. Dependencies are local pseudo target constructs; risk is incorrect list indexing in multiclass-instantiated instruction patterns.

## `sources/llvm-project/llvm/test/TableGen/String.td`
Lexer/parser smoke test for strings containing quote-like text. The class field `string y = "missing terminating '\"' character";` ensures tblgen does not misparse embedded escaped quotes. Its role is pure parser robustness.

## `sources/llvm-project/llvm/test/TableGen/SubRegsAndAliases.td`
Register-info debug test for regunit allocation across subregisters and aliases. Using `SubRegIndex`es `lo`/`hi` and registers `A/B/C/D`, it checks how subregs, aliased subregs, and aliased superregs contribute regunits under `-gen-register-info`; dependency is `llvm/Target/Target.td`. Risk focus is incorrect register-unit sharing, which directly affects liveness and allocation.

## `sources/llvm-project/llvm/test/TableGen/SubRegsLaneBitmask.td`
Negative register-info test for lane-mask exhaustion. A `foreach` creates `sub0`..`sub64` with distinct offsets, and tblgen is expected to fail on `sub64` because lanemask bits run out. It guards resource-limit diagnostics in subregister lane-mask assignment.

## `sources/llvm-project/llvm/test/TableGen/SubtargetFeatureUniqueNames.td`
Negative uniqueness test for `SubtargetFeature` names. Two records with the same feature string `"NameA"` must trigger a duplicate-definition error with note chaining; dependency is `llvm/Target/Target.td`. Integration role is protecting feature-name lookup tables from ambiguous keys.

## `sources/llvm-project/llvm/test/TableGen/SuperSubclassSameName.td`
Template-argument shadowing regression test. `Super`/`Sub` and `Super2`/`Sub2` intentionally reuse template parameter names across inheritance to prove resolution stays lexical and does not confuse superclass formals. It is a parser/type-resolution check, not a backend test.

## `sources/llvm-project/llvm/test/TableGen/TargetInstrInfo.td`
Early design-style instruction-description test showing target-independent instruction schema ideas. `Inst` captures operands, asm, opcode, `Format`, and simplified RTL for copies, immediates, two-address ops, memory ops, and implicit-def/use instructions. It exercises DAG pattern representation and use/def inference concepts, with risk centered on keeping rich instruction semantics representable in TableGen source.

## `sources/llvm-project/llvm/test/TableGen/TargetInstrSpec.td`
Pattern-substitution test over multiclasses. `arith` uses nested `!foreach`, `!subst`, and placeholder defs `REGCLASS`/`INTRINSIC` to instantiate `ADDPS`/`ADDPD` patterns without duplication; local register/intrinsic scaffolding stands in for a target. It validates complex DAG/list rewriting used by real instruction families.

## `sources/llvm-project/llvm/test/TableGen/TargetLibraryInfo.td`
Backend test for `-gen-target-library-info`. `TargetLibCall` records (`cosf`, `sinf`, `fmaxf`, `printf`, `cabs`) check enum generation, string-table packing, ABI declarations, and signature-table encoding after including `TargetLibraryInfoImpl.td`. This is integration-critical because generated library-call IDs and signatures feed optimizer/library-call reasoning.

## `sources/llvm-project/llvm/test/TableGen/TemplateArgRename.td`
Name-collision regression test for template args versus inherited fields. `Before`/`After` and `C1`/`C2` ensure parameter renaming avoids collisions when the same identifier appears in different template/field contexts. It mainly covers symbol-table hygiene.

## `sources/llvm-project/llvm/test/TableGen/Tree.td`
Minimal parser test for unnamed DAG/tree patterns. `Inst<dag T>` with `ADDrr32` and `ADDri32` confirms TableGen can parse nested operator/operand trees that resemble instruction-selection patterns. It is a foundational syntax smoke test.

## `sources/llvm-project/llvm/test/TableGen/TreeNames.td`
Parser test for named DAG operands. `ADDrr32` uses operand names like `$A` and `$def` inside a tree to verify DAG-name parsing and symbol retention. It complements `Tree.td` by covering name-bearing nodes.

## `sources/llvm-project/llvm/test/TableGen/TwoLevelName.td`
Name-pasting and nested multiclass expansion test. `OT1`..`OT5` build vector type records such as `_v16i8`, `_v32i16`, `_v64i16` through `defm` layering and `NAME` substitution; checks confirm final names and field values. Risk covered is incorrect multi-level name composition.

## `sources/llvm-project/llvm/test/TableGen/UnsetBitInit.td`
Bitfield-resolution regression test important to instruction encodings. `A` wires `Inst` bits through unset bits `P/Q` and `src`, and `y/z` test partial bitvector initialization with `?`; the expected output proves variable references are preserved instead of eagerly collapsed to unknowns. This protects backend emitters that rely on unresolved bit-structure for encodings.

## `sources/llvm-project/llvm/test/TableGen/UnterminatedComment.td`
Lexer negative test for unterminated nested comment syntax. It defines one record and then leaves a broken block comment to ensure tblgen fails cleanly. Role is parser robustness.

## `sources/llvm-project/llvm/test/TableGen/ValidIdentifiers.td`
`-gen-ctags` test for anonymous-record naming. It checks that generated names like `anonymous_0`/`anonymous_1` are valid identifiers and coexist with named defs/classes. Integration role is tooling support for editor/tag consumers.

## `sources/llvm-project/llvm/test/TableGen/ValueTypeByHwModeMissingRegInfo.td`
Negative asm-matcher test for register-size inference under hardware modes. `XLenVT` and `XLenRI` define mode-dependent types/info, but `XRegs` omits `RegInfos`, so tblgen must reject it as unable to determine register size; dependency is `llvm/Target/Target.td`. This guards backend correctness when `ValueTypeByHwMode` is used without corresponding register metadata.

## `sources/llvm-project/llvm/test/TableGen/VarLenEncoder.td`
Positive `-gen-emitter` test for variable-length instruction encoding. `MyVarInst`, `MyMemOperand`, `MemOp16`, and `MemOp32` exercise `ascend`/`descend`, operand references, slices, hi/lo normalization, sub-operand addressing, and custom encoders, with `FOO16`/`FOO32` checking exact emitted bit widths and insertion code. It directly validates binary-emitter generation.

## `sources/llvm-project/llvm/test/TableGen/VarLenEncoderHwModes.td`
VarLen emitter test for mode-dependent encodings. `foo`, `bar`, and `baz` use `EncodingByHwMode` and `InstructionEncoding` records across `ModeA`/`ModeB`, verifying per-mode bit tables, dispatch switches, and unreachable handling for undefined modes. Risk covered is incorrect mode selection in emitted encoders.

## `sources/llvm-project/llvm/test/TableGen/aarch64-apple-tuning-features.td`
Integration test against real `AArch64.td` records via `-print-records`. It asserts the resolved `Implies` lists for Apple tuning features (`TuneAppleA7`..`TuneAppleM5`) after inheritance and add/remove deltas, using `sed` normalization and `FileCheck`. Study note: this is a high-value configuration lockfile for subtarget-tuning feature composition.

## `sources/llvm-project/llvm/test/TableGen/address-space-patfrags.td`
DAG-isel and GlobalISel test for memory-pattern fragments with address-space/alignment constraints. `pat_frag_a`, `pat_frag_b`, `truncstorei16_addrspace`, and related `Pat` rules verify generated matcher predicates for load/store address spaces, alignment checks, and truncstore size semantics; dependency is `llvm/Target/Target.td`. It protects memory-operand matching logic across both selector backends.

## `sources/llvm-project/llvm/test/TableGen/ambiguous-composition.td`
Register-info warning test for ambiguous composed subregister indices. It builds one case where apparent ambiguity is false (`FPR`/`VPR` hierarchy) and one where it is real (`GPR` hierarchy), checking that only the legitimate `subreg_l64 + subreg_l32` warning remains. This matters for correct subreg composition tables used by register allocators and subregister queries.

## `sources/llvm-project/llvm/test/TableGen/anonymous-location.td`
Detailed-records location test for anonymous class instantiations. Accesses `A<10>.Num` and `A<11>.Num` inside `def y` and checks that the synthesized anonymous records report the use-site line, not the class definition line. It guards diagnostic/source-location fidelity.

## `sources/llvm-project/llvm/test/TableGen/arithmetic.td`
Functional test for arithmetic/bitwise bang operators on `bits`. Class `A` computes `!add`, `!sub`, `!and`, `!or`, `!xor`, shifts, and signed shift-right across differing widths, while `A1` checks negative-int `!sra`. It serves as a compact semantic baseline for numeric constant folding.

## `sources/llvm-project/llvm/test/TableGen/assert.td`
Comprehensive semantics and diagnostics test for `assert`. It covers top-level asserts, record/class/multiclass asserts, anonymous-class invocation, inherited fields, foreach behavior, and “fail once” expectations with precise error locations. Integration role is enforcing that TableGen assertions behave predictably across all scopes.

## `sources/llvm-project/llvm/test/TableGen/bare-minimum-psets.td`
Register-info generation test for the smallest valid pressure-set configuration. `D_32` alone gets a pressure set while `S_32`, `SD_32`, and tuple-derived classes suppress theirs via `GeneratePressureSet = 0`; dependency is `llvm/Target/Target.td`. Risk covered is accidental generation of empty/extra pressure sets and incorrect RC-to-pset mapping.

## `sources/llvm-project/llvm/test/TableGen/cast-list-initializer.td`
Small test that `!cast<int>` works inside list literals. `Foo<bits<8>>` converts a bitvector and another inline bits literal into `list<int>` fields, checking constant conversion in aggregate initializers. It guards expression typing inside list construction.

## `sources/llvm-project/llvm/test/TableGen/cast-multiclass.td`
Multiclass control-flow test using `!cast` from string names to records. `P<string AStr>` casts to `AClass`, feeds the `Cond` bit through `BoolToList`, and conditionally emits `SubDef`; `A0` should produce nothing, `A1` one def. Study note: this exercises record lookup plus list-driven multiclass expansion.

## `sources/llvm-project/llvm/test/TableGen/cast-string.td`
String-cast semantics test. Records `Rec0`..`Rec4` show `!cast<string>` from strings, ints, bits, bitvectors, and records, while `ERROR1` ensures lists cannot be fully resolved as strings. It validates pretty-print conversions and their failure mode.

## `sources/llvm-project/llvm/test/TableGen/cast-typeerror.td`
Negative type-check for `!cast`. `C<string name>` expects a `B`, but `Test : C<"A0">` resolves to `A0 : A`, so tblgen must emit an expected-type mismatch. Role is strict dynamic-type enforcement on record casts.

## `sources/llvm-project/llvm/test/TableGen/cast.td`
Positive `!cast<Intrinsic>` test for name-derived instruction patterns. `arith` and `arith_int` build `ADD` variants by concatenating `_ps`/`_pd` onto a base intrinsic name and casting that string to a record. It validates one of the common real-world metaprogramming patterns in target descriptions.

## `sources/llvm-project/llvm/test/TableGen/cc-assign-to-reg-tuple.td`
Calling-convention backend test for `CCAssignToRegTuple`. It uses tuple names from `reg-with-subregs-common.td` to allocate scalar, pair, quad, and full-vector tuples, and includes negative cases for undefined tuple strings and direct tuple-record use. This is ABI-relevant: it locks down tuple-based physical-register assignment codegen.

## `sources/llvm-project/llvm/test/TableGen/check-duplicate-tuple-regs.td`
Negative register-info test for duplicate register-tuple definitions. `GPR128_Aligned` intentionally redefines `R0_R1_R2_R3`, and tblgen must reject it. It protects tuple name uniqueness in generated register hierarchies.

## `sources/llvm-project/llvm/test/TableGen/code.td`
Type/interpolation test for `code` values. Classes `A`..`D` show that `code` can round-trip as `code` and `string`, can be built via paste or `!strconcat`, and that `!cast<code>` is forbidden. Integration role is ensuring code-valued fields stay a restricted, backend-safe literal type.

## `sources/llvm-project/llvm/test/TableGen/compare.td`
Broad semantics test for comparison bang operators. It checks `!eq`/`!ne`/ordering across `bit`, `bits`, `int`, `string`, and records, plus error cases for unsupported operand kinds. This is foundational constant-folding/type-check coverage.

## `sources/llvm-project/llvm/test/TableGen/cond-bitlist.td`
`!cond` test with mixed literal forms feeding a `bits<2>` result. Class `S<int s>` accepts brace lists, bit literals, ints, and `?` as branch results and confirms correct normalization. It validates branch-type unification for bitvector outputs.

## `sources/llvm-project/llvm/test/TableGen/cond-default.td`
Negative test for `!cond` without a true branch. `Zero : C<0>` must fail because neither condition matches and there is no default arm. It guards complete-coverage diagnostics for conditional expressions.

## `sources/llvm-project/llvm/test/TableGen/cond-empty-list-arg.td`
`!cond` test with empty list values. `C<bit cond>` switches between populated and empty `list<int>` values for `X` and `Y`, proving empty lists preserve type information and resolve correctly. It complements `if-empty-list-arg.td`.

## `sources/llvm-project/llvm/test/TableGen/cond-inheritance.td`
Inheritance propagation test for `!cond`. `getInt`, `I1`, and `I2` ensure a conditional value computed in a helper class remains resolved through one more inheritance layer. It guards lazy-evaluation/state propagation bugs.

## `sources/llvm-project/llvm/test/TableGen/cond-let.td`
`!cond` inside `let` bit assignments. `C<bits<3>, bits<4>, bit>` fills slices of `n` using conditional scalars and sub-bitvectors, checking that conditional expressions can drive bitrange assignments and normalize to concrete bits in instantiated defs. This is relevant to encoding-field construction.

## `sources/llvm-project/llvm/test/TableGen/cond-list.td`
List-typed `!cond` evaluation test. Classes `A`, `B`, `BB`, and `BBB` choose between first/rest list entries depending on tail emptiness, and the results must survive inheritance. Risk covered is incorrect list typing or tail/empty interaction in conditionals.

## `sources/llvm-project/llvm/test/TableGen/cond-subclass.td`
Subtype-join test for `!cond`. `EX` chooses between `E1` and `E2` but stores the result in base type `E`, proving that branches of different subclasses can initialize a common supertype. It covers conditional type promotion for record values.

## `sources/llvm-project/llvm/test/TableGen/cond-type.td`
Negative version of the previous case. `X` tries to store a `!cond` over `B`/`C` into field type `C`, but the expression’s common type is `A`, so tblgen must reject it. This protects sound type-join behavior.

## `sources/llvm-project/llvm/test/TableGen/cond-usage.td`
Behavioral test that `!cond` returns the first true arm, not the last. `A<int x>` orders overlapping conditions and confirms `ten` wins over later `TEN`, while fallback `unknown` works. It is a core semantics lock.

## `sources/llvm-project/llvm/test/TableGen/condsbit.td`
Small `!cond` test with `bit`-typed conditions and results. `A<bit>` demonstrates integer, `bit`, and `bits<1>` outputs selected from a bit predicate. Role is verifying scalar conditional coercions.

## `sources/llvm-project/llvm/test/TableGen/dag-functional.td`
Large functional test for DAG constructors/operators. It exercises `!dag`, `!con`, `!foldl`, named/unnamed DAG args, lists of DAGs, record operands, and operator parameters via classes `Aint`, `Adag`, `Anode`, `B`, `C`, `E`. Study note: this file is a compact catalog of DAG-valued metaprogramming idioms.

## `sources/llvm-project/llvm/test/TableGen/dag-isel-complexpattern.td`
SelectionDAG matcher-generation test for typed `ComplexPattern` use. `CP32` plus `INSTR` verify that `(CP32)` contributes an `i32` type check before complex-pattern selection in an otherwise ambiguous integer context. It guards a real selector ambiguity class.

## `sources/llvm-project/llvm/test/TableGen/dag-isel-instrument.td`
`-instrument-coverage` test for DAG isel. `INSTR` matching `udivrem` must emit `OPC_Coverage` after node emission, and helper tables must map coverage indices back to pattern/include strings. Integration role is selector coverage tooling.

## `sources/llvm-project/llvm/test/TableGen/dag-isel-regclass-emit-enum.td`
DAG-isel emission test for large register-class enum IDs. It defines more than 128 `RegisterClass`es and checks that matcher emission encodes small IDs directly but uses multi-byte integer emission for IDs above 127. This protects binary encoding of matcher tables.

## `sources/llvm-project/llvm/test/TableGen/dag-isel-res-order.td`
Result-order test for multi-result DAG patterns. `INSTR` matches `udivrem` and ensures `Results = #2 #3` and `OPC_CompleteMatch` preserve the record’s operand order (`r1`, `r0`) versus DAG result order. This matters for correct multi-def instruction selection.

## `sources/llvm-project/llvm/test/TableGen/dag-isel-subregs.td`
DAG-isel test for subregister indices emitted from subreg-composed patterns. `EXTRACT_SUBREG` patterns for low and high subvectors verify emitted integer IDs for `sub0_sub1` and `sub30_sub31`, including large encoded values. It ties selector generation to register-subreg metadata.

## `sources/llvm-project/llvm/test/TableGen/dag-pattern-crash-on-set.td`
Negative DAG-isel test for illegal use of `set` in input patterns. `CrashPat` should produce a clean “unknown node type 'set'” error instead of crashing. It guards matcher parser robustness.

## `sources/llvm-project/llvm/test/TableGen/dag-subst.td`
Regression test for `!subst` preserving DAG operator names. Record `a` substitutes `FPR32` with `FPR32_NEW` across a nested pattern and checks that the operator name `one_frag:$frg` survives. This protects source-to-source DAG rewrites used in pattern generation.

## `sources/llvm-project/llvm/test/TableGen/def-multiple-operands.td`
Instr-info backend test for complex def operands. `Reg3Opnd` expands to three machine operands, and `InstA` uses it as one logical output plus one input; the generated `MCInstrDesc` must report `NumOperands = 4` and `NumDefs = 3`. This is directly ABI/backend relevant for operand indexing.

## `sources/llvm-project/llvm/test/TableGen/defmclass.td`
Multiclass inheritance/field-override test. `XD`, `XS`, `VEX`, `I`, and multiclasses `R/M/Y` verify that inherited fields like `Prefix` and `hasVEX_4VPrefix` resolve correctly through stacked `defm` composition, and that anonymous `defm` instances do not collide. It targets multiclass composition semantics.

## `sources/llvm-project/llvm/test/TableGen/defset-typeerror.td`
Negative type-check for `defset`. `defset list<B> Bs` contains `A0 : A<1>`, which must be rejected as an incompatible record type. This protects typed record-collection semantics.

## `sources/llvm-project/llvm/test/TableGen/defset.td`
Positive `defset` test showing accumulation across local defs, loops, nested defsets, and multiclasses. `As`/`SubAs` feed `!foldl` into `Sum` and later `foreach` loops, proving ordered set contents and visibility. Integration role is validating defset as a first-class iterable record collection.

## `sources/llvm-project/llvm/test/TableGen/deftype.td`
Feature test for type aliases. It defines aliases for primitive, container, and alias-of-alias types, uses them in `test`, and includes duplicate-name and invalid-class-alias negative cases. This is core type-system surface area for newer TableGen syntax.

## `sources/llvm-project/llvm/test/TableGen/defvar.td`
Comprehensive scope/shadowing test for `defvar`. It covers global/local variables, multiclass scope, foreach/if blocks, shadowing against globals/template args/loop iterators, field name collisions, and top-level `let` scoping. Study note: this file is the main reference for variable-lookup precedence.

## `sources/llvm-project/llvm/test/TableGen/depfile.td`
Driver-level test for `-d` depfile emission. It verifies that depfiles always include the primary input path for file-based input and become target-only when reading from stdin. Integration role is build-system correctness for Ninja/CMake incremental rebuilds.

## `sources/llvm-project/llvm/test/TableGen/detailed-records.td`
Backend test for `-print-detailed-records`. It ensures global variables, classes, named defs, empty-name defs, and anonymous defs all appear in the detailed output. This is mainly diagnostic/tooling coverage.

## `sources/llvm-project/llvm/test/TableGen/directive1.td`
Large directive-generation integration test using `DirectiveBase.td`. `TestDirectiveLanguage`, clauses `ClauseA/B/C`, enum values `TDLCV_*`, and directive `TDL_DirA` verify generated declaration enums, helper APIs, Flang clause sets/parsers/unparsers, Clang clause macros, and directive implementation tables. Risk covered is schema-to-generated-code drift across multiple frontend consumers.

## `sources/llvm-project/llvm/test/TableGen/directive2.td`
Variant directive-generation test focusing on implicit/default clauses, include-header configuration, version ranges, custom clang/flang classes, optional/default clause values, and generated parser/unparser behavior. It complements `directive1.td` by covering alternate schema knobs and versioned-clause constraints.

## `sources/llvm-project/llvm/test/TableGen/directive3.td`
Negative directive-schema validation test. `TDL_DirA` repeats clauses across `allowedClauses`, `allowedOnceClauses`, and `requiredClauses`, and tblgen must report duplicates and a summary error. It protects directive-definition consistency before code generation.

## `sources/llvm-project/llvm/test/TableGen/dump.td`
Diagnostics test for the `dump` statement. It dumps strings, records via `!repr`, variables, DAG args, multiclass parameters, code values, defsets, and control-flow-dependent messages with file/line notes. Integration role is ensuring debug instrumentation remains expressive and source-located.

## `sources/llvm-project/llvm/test/TableGen/duplicate-include.inc`
Tiny include-guarded helper file defining `InInclude`. Its only role is supporting duplicate-include behavior testing.

## `sources/llvm-project/llvm/test/TableGen/duplicate-include.td`
Include-processing regression test. It includes `duplicate-include.inc` twice and expects only one `InInclude` def because the `.inc` file uses preprocessor guards. This covers include/preprocessor interaction.

## `sources/llvm-project/llvm/test/TableGen/empty-psets.td`
Negative register-info test for zero pressure sets. A single register class disables `GeneratePressureSet`, leaving no pressure-set data, and tblgen must fail with `RegUnitSets cannot be empty!`. This protects register-pressure model sanity.

## `sources/llvm-project/llvm/test/TableGen/empty.td`
Semantics test for `!empty` over DAGs, lists, and strings. `D`, `L`, and `S` prove emptiness detection and its negation across representative values. It is a basic constant-folding baseline.

## `sources/llvm-project/llvm/test/TableGen/eq-unset.td`
Negative regression for comparing `?`. `!eq(?, 0)` inside `Z1` must error cleanly instead of asserting because `!eq` requires typed operands. It specifically guards an `UnsetInit` crash class.

## `sources/llvm-project/llvm/test/TableGen/eq.td`
Simple positive test for `!eq`/`!ne` in `!if` expressions and direct bit comparisons. `Derived<"true"/"false">` and `X_NE` validate string equality and inequality semantics. Role is core comparator coverage.

## `sources/llvm-project/llvm/test/TableGen/eqbit.td`
Bit-comparison variant of the above. `A<bit>` uses `!eq` and `!ne` against literal `1` to select integer outputs, proving bit operands behave as expected in conditionals. It is a small semantics lock.

## `sources/llvm-project/llvm/test/TableGen/exists-error-non-string.td`
Negative type-check for `!exists`. Passing integer `123` instead of a string must be rejected. It enforces the operator’s name-based API.

## `sources/llvm-project/llvm/test/TableGen/exists-error-record.td`
Negative guidance test for `!exists`. Passing a record value `a` must fail with the specific suggestion to use `!isa` instead. This improves ergonomics around similarly named reflection operators.

## `sources/llvm-project/llvm/test/TableGen/exists-error-uninitialized.td`
Negative `!exists` test for `?`. Uninitialized values are not acceptable name arguments, and tblgen must diagnose the bad argument type. It covers another crash-prone edge.

## `sources/llvm-project/llvm/test/TableGen/exists.td`
Positive reflection test for `!exists<Class>("name")`. It covers subclass matching, self-references, forward/non-forward visibility, and use in `if`, `foreach`, and multiclasses. Study note: this file documents `!exists` as a name lookup over currently known records of a compatible type.

## `sources/llvm-project/llvm/test/TableGen/field-access-initializers.td`
Regression test for field access in initializers with unresolved values. `B<A impl>` inherits `A` and assigns `value = impl.value`; instantiated `B1 : B<A1>` should keep `?`, not crash. It targets field-propagation safety when referenced fields are unset.

## `sources/llvm-project/llvm/test/TableGen/filter.td`
Functional test for `!filter`. It filters empty/singleton/string/int/record lists, uses captured loop variables, and includes a negative unresolved-expression case. Integration role is validating predicate-based list comprehension semantics.

## `sources/llvm-project/llvm/test/TableGen/find.td`
String-search test for `!find`. It covers first/next occurrence, missing matches, substring-at-position logic, and start-position bounds errors via `Rec01`..`Rec06`. This is core string-processing functionality used in metaprogramming and assertions.

## `sources/llvm-project/llvm/test/TableGen/foldl.td`
Functional test for `!foldl` across ints and nested lists. `Sum`, `Flatten`, and helper classes `C/D/E` validate accumulation, flattening, and scoping isolation of fold variables `a/b`. It is the primary coverage for reduction semantics.

## `sources/llvm-project/llvm/test/TableGen/foreach-eval.td`
Evaluation test for `!foreach` on DAGs, lists, and list-of-DAG/list-of-list contexts. Classes `D`, `I`, `J1`, and `J2` combine `!foreach` with `!subst` and nested traversal, checking structural transformation results. Risk focus is correct per-element substitution without type loss.

## `sources/llvm-project/llvm/test/TableGen/foreach-leak.td`
Scope-leak regression for `!foreach` variables. `A`, `B`, and `C` reuse iterator name `a` in nested contexts and require inner bindings to shadow outer ones cleanly. It protects lexical scoping of foreach variables.

## `sources/llvm-project/llvm/test/TableGen/foreach-multiclass.td`
Extensive test of `foreach` inside multiclasses and `defm`. It covers empty/non-empty lists, loop-derived names, inherited multiclasses, nested loops, conditional loop-driven emission, and using loop-sourced records as multiclass args. Study note: this is the most complete reference for how `foreach` interacts with `defm`.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors0.td`
Parser negative test for malformed range syntax `0 -` inside `foreach`. It expects tokenization and “expected integer value as end of range” diagnostics without cascading into unrelated errors. Role is range-parser robustness.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors1.td`
Negative test for ranges starting at a negative value. `foreach Index = -1 - 0` must be rejected as an invalid negative range. It enforces current range grammar restrictions.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors2.td`
Negative range test using a record field that resolves negative. `Constants.NegOne` feeding the upper bound must still trigger `invalid range, cannot be negative`. This ensures semantic checking happens after field resolution.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors3.td`
Negative parser test for non-integer range bounds. `"0" - 1` must fail as “expected integer or bitrange”. It guards type checking in range syntax.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors4.td`
Negative parser test for an undefined variable in `foreach`. `foo` must be diagnosed first, followed by “expected declaration in for”, and the parser must not crash. Role is error recovery.

## `sources/llvm-project/llvm/test/TableGen/foreach-range-parse-errors5.td`
Negative parser test for bit-literal range bounds. `0b110 - 0b111` is not accepted as an integer range and must error. It locks down the accepted bound forms.

## `sources/llvm-project/llvm/test/TableGen/foreach-variable-range.td`
Positive test for variable-backed inclusive ranges and multi-range sets in `foreach`. It uses `Constants.*` fields with many whitespace layouts plus `{a...b, c...d}` forms to prove parsing and expansion are insensitive to spacing. This file is the canonical range-syntax coverage.

## `sources/llvm-project/llvm/test/TableGen/foreach.td`
Basic `!foreach` expression test over string and int lists. Classes `B/C/D/X/Y` show per-element string substitution, casts to strings, and arithmetic transformations. It provides the minimal positive baseline before the more advanced foreach files.

## `sources/llvm-project/llvm/test/TableGen/generic-tables-instruction.td`
`-gen-searchable-tables` test where the primary key is `Instruction`. `MyInstr` and `MyInfoEntry` verify direct-index lookup for contiguous opcodes, binary search for non-contiguous ones, and contiguous `SearchIndex` optimization on another field. This is backend/tooling relevant because generated lookup strategy changes codegen shape.

## `sources/llvm-project/llvm/test/TableGen/generic-tables-return-range.td`
Searchable-table test for duplicate primary keys with range returns. `SysReg` table `List1` sets `PrimaryKeyReturnRange = true`, so lookup by encoding emits `std::equal_range` and returns `iterator_range<const SysReg *>`. It covers multi-hit searchable table generation.

## `sources/llvm-project/llvm/test/TableGen/generic-tables.td`
Broad feature test for `GenericEnum`, `GenericTable`, and `SearchIndex`. It covers filtered rows, explicit field type overrides (`code`, enum), primary-key generation, early-out range checks, secondary indexes, duplicate-table views, and missing-field errors. Integration role is validating the general-purpose searchable-table backend used by multiple subsystems.

## `sources/llvm-project/llvm/test/TableGen/get-named-operand-idx.td`
Instr-info backend test for named operand lookup tables. `InstBase` enables `UseNamedOperandTable`, and `InstA/B/C/D` verify global `OpName` enum construction, per-opcode instruction-index compression, and bidirectional name/index maps while skipping disabled records. This is important for assembler/disassembler/helpers that address operands symbolically.

## `sources/llvm-project/llvm/test/TableGen/get-operand-type-no-expand.td`
Instr-info backend test for `-instr-info-expand-mi-operand-info=0`. `ComplexOperand` uses `MIOperandInfo`, and `InstA` verifies that operand-type tables either expand to primitive suboperands or preserve complex operands as single entries depending on the flag. It directly affects machine-instr operand metadata consumers.

## `sources/llvm-project/llvm/test/TableGen/get-operand-type.td`
Default-mode companion test for operand-type emission. `InstA/B/C` ensure `GET_INSTRINFO_OPERAND_TYPE` emits flattened operand-type arrays and offsets for plain operands, unknowns, register classes, and register operands. It is the baseline for operand-type introspection.

## `sources/llvm-project/llvm/test/TableGen/getbit-cond.td`
Regression test for unresolved `!cond` inside a bitfield extraction context. `C<bit val>` assigns `word{0}` from `!cond(val : flag)`, and class output should preserve the symbolic conditional while instantiated `One` resolves it to `1`. It protects delayed evaluation in bit slicing.

## `sources/llvm-project/llvm/test/TableGen/getbit-foldl.td`
Similar regression for `!foldl` inside bitfield assignment. `word{0}` receives a fold over `val` and `lst`, and the class/def outputs prove symbolic preservation then concrete resolution. This matters for complex bit-assembly expressions.

## `sources/llvm-project/llvm/test/TableGen/getsetdagop.td`
Large functional and negative test for DAG introspection/mutation operators: `!getdagop`, `!setdagop`, `!getdagopname`, `!setdagopname`, `!getdagarg`, `!setdagarg`, `!getdagname`, `!setdagname`, and type-cast variants. It covers type checking, index/name lookup, nested DAG extraction, unset values, and class-typed operator access. Study note: this is the main executable spec for TableGen DAG manipulation.

## `sources/llvm-project/llvm/test/TableGen/if-empty-list-arg.td`
Parser/type-check smoke test that `!if` accepts empty lists as either branch. `C<bit cond>` defines `X` and `Y` with one empty-branch each; there are no checks because successful parsing/type resolution is the point. It complements the checked `cond` variant.

## `sources/llvm-project/llvm/test/TableGen/if-type.td`
Negative subtype-join test for `!if`. Choosing between `B` and `C` and storing into `C` must fail because the expression type collapses to `A`. It mirrors `cond-type.td` for the binary conditional operator.

## `sources/llvm-project/llvm/test/TableGen/if-unresolved-cast.td`
Negative control-flow test for an unresolved cast inside `if`. `!cast<A>("").x` should report an undefined record reference instead of crashing during condition evaluation. It covers error propagation through `if`.

## `sources/llvm-project/llvm/test/TableGen/if.td`
Comprehensive `!if` semantics test. It covers nested bit-slice assignments, propagation through inheritance, record-subtype joins, boolean/int truthiness, and list selection, making it the binary-conditional counterpart to `assert.td`/`cond*.td`. Study note: this is the primary executable spec for `!if`.

## `sources/llvm-project/llvm/test/TableGen/ifbit.td`
Minimal `!if` test with `bit` condition and scalar/bitvector outputs. `A<bit>` shows integer, `bit`, and `bits<1>` branch selection. It is a compact sanity test.

## `sources/llvm-project/llvm/test/TableGen/ifstmt.td`
Statement-level `if` test, distinct from `!if`. It covers top-level conditional defs, loop-dependent conditions, multiclass-parameter conditions, dangling-else binding, and forbidden use inside record/class bodies. Integration role is validating control-flow syntax for declaration emission.

## `sources/llvm-project/llvm/test/TableGen/incompatible-field-override.td`
Regression test for bad field redeclaration. `Y : X` changes `F` from `int` to `string`, which should produce a clean incompatibility error rather than leaving a null `Value` and crashing later when `D = !add(F,1)` is resolved. It targets a specific null-pointer/assertion bug.

## `sources/llvm-project/llvm/test/TableGen/inhibit-pset.td`
Register-info test for suppressing pressure-set generation on one class while still generating it for another overlapping class. `XR32` disables `GeneratePressureSet`, but `GPR32_AND_XR32` and the imported `GPR32` still lead to exactly one visible pset. It checks pset filtering logic in mixed-class targets.

## `sources/llvm-project/llvm/test/TableGen/initialized.td`
Semantics test for `!initialized`. It covers direct literals, unset values, accessing possibly unset fields (`Y.str`), list construction around unset members, and propagation through record-typed arguments. This operator is important for defensive metaprogramming around partial initialization.

## `sources/llvm-project/llvm/test/TableGen/instances.td`
Reflection test for `!instances<Class>(regex?)`. It checks subtype inclusion, regex filtering, visibility during class and multiclass expansion, self-recurrence exclusion, and default/anonymous argument instantiations, plus argument-validation errors. Study note: this file documents the temporal aspect of “currently defined instances”.

## `sources/llvm-project/llvm/test/TableGen/interleave.td`
Functional test for `!interleave` joining lists into strings/code. It covers empty/singleton/mixed string lists, int lists, bits, bit lists, transformed lists, and invalid non-joinable element types. Integration role is validating a common code-generation helper for readable emitted text.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-arginfo.td`
Intrinsic backend test for pretty-print metadata. `ArgInfo`, `ArgName`, and `ImmArgPrinter` attached to `int_dummy_foo_bar` and `int_my_fadd_f32` must generate dispatch code in `printImmArg`. This is part of LLVM intrinsic diagnostics/user-facing formatting.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-attrs.td`
Intrinsic backend test for function and argument attribute tables. `int_random_gen` and `int_deref_ptr_ret` verify deduplicated attribute-set numbering, `AttributeSet` construction, and mapping tables emitted by `-gen-intrinsic-impl`. This is ABI/optimizer relevant because intrinsic attributes drive IR semantics.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-duplicate-name.td`
Negative intrinsic-definition test for explicit duplicate names. `int_foo0` and `int_foo1` both name `llvm.foo`, and tblgen must emit an error with a previous-definition note. It guards intrinsic namespace uniqueness.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-long-name.td`
Stress test for long intrinsic names in enum generation. It ensures the backend can emit very long enumerator comments/names without crashing or truncating incorrectly. The visible risk is output-buffer and formatting robustness.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-manual-name.td`
Quality-of-diagnostics test for manually specifying the default intrinsic name. `int_foo0` names `llvm.foo0`, matching what tblgen would derive, so a note suggests dropping the explicit name. It is a lint-like behavior check.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-overload-conflict.td`
Intrinsic-enum test for prefix conflicts with overloaded intrinsic mangling. The positive half shows safe names like `foo_bar`; the negative `CONFLICT` half enumerates names whose suffixes look like mangled types and therefore collide with overloaded `llvm.foo`. This protects intrinsic-name decoding and overload resolution.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-overload-dependent-type-validation.td`
Negative validation suite for dependent intrinsic types. `LLVMMatchType`, `LLVMScalarOrSameVectorWidth`, and `LLVMVectorOfAnyPointersToElt` intentionally reference non-`llvm_any*` overload slots or out-of-range slots across `TEST0`..`TEST4`, and tblgen must reject each. It guards intrinsic type-schema correctness.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-prefix-error.td`
Negative CLI test for `--intrinsic-prefix`. With `gen1` and `gen2` targets defined, asking for unknown prefix `gen3` must produce a targeted error listing known targets. This is driver validation rather than record semantics.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-struct.td`
Intrinsic backend stress test for multiple return values. It checks enum ordering and long IIT encoding generation for 0, 1, 2, 9, 10, and 257 returns, plus the hard error for 258. This is directly relevant to intrinsic ABI encoding limits.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-target-prefix-for-target-independent.td`
Negative naming test ensuring target-independent intrinsics cannot masquerade as target-prefixed ones. `int_aarch64_foo` must be rejected because `llvm.aarch64.*` is reserved for AArch64 target intrinsics. It protects intrinsic namespace partitioning.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-varargs-validation.td`
Negative validation suite for `llvm_vararg_ty`. It proves varargs cannot appear in returns and must be the final parameter type, across several malformed signatures. This is essential for sane intrinsic prototype lowering.

## `sources/llvm-project/llvm/test/TableGen/intrinsic-varargs.td`
Positive intrinsic encoding test for a varargs-only signature. `int_foo` should cause the long IIT table to contain the vararg marker sequence. It is the companion to the validation file.

## `sources/llvm-project/llvm/test/TableGen/invalid-macro-name-command-line.td`
Driver argument-validation test for `-D`. It covers malformed macro names containing `=`, leading digits, invalid punctuation, and missing values. Integration role is command-line hygiene.

## `sources/llvm-project/llvm/test/TableGen/invalid-type-cast-patfrags.td`
Negative DAG-isel test for malformed pattern type-cast DAGs. The `ERROR1`..`ERROR4` cases validate arity checks, empty type-cast lists, multi-operand casts, and illegal names on type-cast nodes; dependencies include `GlobalISelEmitterCommon.td`. It protects matcher parsing for typed pattern fragments.

## `sources/llvm-project/llvm/test/TableGen/invalid_typecast_assert.td`
Crash-regression test for a misclassified type-cast in a load pattern. `MY_LOAD` plus the bad `Pat` should emit clear errors (“Type cast only takes one operand”, “cannot update node type from unknown operand”) instead of asserting. It guards a specific SelectionDAG pattern parser failure.

## `sources/llvm-project/llvm/test/TableGen/isa-non-primary.td`
`!isa` test across non-primary base classes. `D` inherits from `B` and `C`, and `Op<E1>` must see that `E1` is-a `C` while `E2` is not. It validates subtype checks over multiple inheritance, not just the first parent.

## `sources/llvm-project/llvm/test/TableGen/isa.td`
Basic `!isa` reflection test. `X` returns whether an `A` is a `B`, and `Y` combines `!isa` with `!cast` to read subclass fields conditionally. This is the minimal subtype-query baseline.

## `sources/llvm-project/llvm/test/TableGen/let-append-bitrange-error.td`
Negative test for `let append` on bitranges. `flags{0-3}` must be rejected because append/prepend only apply to whole fields of appendable types. It protects the new syntax from ambiguous partial-field semantics.

## `sources/llvm-project/llvm/test/TableGen/let-append-error.td`
Negative test for `let append` on unsupported scalar fields. Attempting to append to `int count` must produce a type-specific error. This defines the accepted field categories for append/prepend.

## `sources/llvm-project/llvm/test/TableGen/let-append-toplevel.td`
Top-level `let append`/`let prepend` feature test. It covers multiple modifiers in one `let`, nesting, string/list concatenation, and contextual-keyword cases where fields are literally named `append` or `prepend`. Study note: this file documents top-level scoping and syntax for the feature.

## `sources/llvm-project/llvm/test/TableGen/let-append.td`
Main body-scope test for `let append`/`let prepend`. It covers lists, strings, code, dags, unset fields, inheritance accumulation, multiple inheritance precedence, template-argument fields, multiclasses, contextual keyword usage, and override-after-append semantics. This is the core behavioral spec for append/prepend field modification.

## `sources/llvm-project/llvm/test/TableGen/let-prepend-error.td`
Negative test for `let prepend` on unsupported scalar fields. Like the append error case, it ensures `int` cannot be prepended to. It guards symmetric validation.

## `sources/llvm-project/llvm/test/TableGen/letUnknownValue.td`
Negative test that `let` can only target preexisting fields. Inside an anonymous record, `let abc = []` must report `Value 'abc' unknown!` with caret diagnostics. Role is precise error reporting for bad `let` targets.

## `sources/llvm-project/llvm/test/TableGen/lisp.td`
Small list-processing example using `!head`, `!tail`, and `!empty`. `NameList` composes `List`, `CAR`, and `CDR` to emulate Lisp-style list decomposition. It serves as compact documentation for list primitives.

## `sources/llvm-project/llvm/test/TableGen/list-element-bitref.td`
Bit-selection test on list elements. `C<list<bits<4>>>` indexes list members and slices their bits, then uses one bit in an `!if`. It validates combined list-index and bitrange semantics.

## `sources/llvm-project/llvm/test/TableGen/listconcat.td`
Functional test for `!listconcat`, including empty-list typing and variadic concatenation. `A`, `X`, and `Y` show integer and string list concatenation patterns that must normalize as expected. It is a foundational list operator test.

## `sources/llvm-project/llvm/test/TableGen/listflatten-error.td`
Negative test for `!listflatten` on a non-list argument. `Flatten<int A>` must fail with “expected list type argument in unary operator”. It defines operator typing boundaries.

## `sources/llvm-project/llvm/test/TableGen/listflatten.td`
Positive `!listflatten` test across several nesting depths. `Flatten` builds nested lists through `!foreach`, flattens fully and partially, and checks that already-flat string lists are unchanged. This is the core flattening semantics test.

## `sources/llvm-project/llvm/test/TableGen/listpaste.td`
Alternative syntax test where `#` concatenates lists. `A` and `A1` verify that list-paste behaves like `!listconcat`, including empty-list cases and direct list literals. It guards parser/operator overloading for `#`.

## `sources/llvm-project/llvm/test/TableGen/listremove.td`
Small functional test for `!listremove`. Class `X` removes zero, one, repeated, and all matching strings from a base list, demonstrating set-like removal while preserving order of survivors. It is a basic list-transformation baseline.

## `sources/llvm-project/llvm/test/TableGen/listsplat.td`
Functional and negative test for `!listsplat`. `X` and `Y` generate repeated int/string lists for counts `0..2`, while `ERROR1` rejects negative counts. This operator is also used indirectly in intrinsic tests, so its semantics matter broadly.

## `sources/llvm-project/llvm/test/TableGen/lit.local.cfg`
Local Lit configuration for the TableGen test directory. It sets `.td` suffix discovery, excludes helper dirs, and uses Python `ShTest` on AIX because system `diff` lacks `--strip-trailing-cr`. Integration role is test-runner portability, not TableGen semantics.

## `sources/llvm-project/llvm/test/TableGen/match.td`
Regex-matching operator test for `!match`. It validates true/false cases and error reporting for wrong operand types, wrong arity, and invalid regexes. This is the regex companion to `find.td`.
