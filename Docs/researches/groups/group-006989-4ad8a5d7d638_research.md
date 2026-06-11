## `sources/llvm-project/llvm/test/TableGen/ArtificialSubregs.td`
Purpose: register-info regression for artificial subregisters combined with `CoveredBySubRegs`, especially when those registers participate in `RegisterTuples`. Key defs are `ssub`/`dsub`/`qsub` plus artificial `*_hi` indices and tuple classes (`STuples*`, `DTuples*`); it depends on `llvm/Target/Target.td` and `-gen-register-info -register-info-debug`. Integration role: guards TableGen’s inferred lane masks, composed indices, tuple subregs, and class coverage. Risk/study note: this is sensitive to inferred lane-mask numbering and to propagation of artificial-ness through composed tuple subregs.

## `sources/llvm-project/llvm/test/TableGen/AsmMatcherFullCustomConversionMethod.td`
Purpose: checks asm-matcher emission when instructions use a fully custom `AsmMatchConverter`. Important symbols are `ArchInstruction` with `AsmMatchConverter = "ConvertInstr"` and the `CHECK` that `ConversionTable` has width 3 and only one signature row. Role: ensures custom conversion methods do not bloat or mis-shape matcher conversion tables. Risk/study note: a small generator change in signature counting or sentinel handling would break this test.

## `sources/llvm-project/llvm/test/TableGen/AsmPredicateCombining.td`
Purpose: verifies `AssemblerPredicate` boolean composition across disassembler, asm matcher, and asm writer backends. Key defs are `AsmPred1..4` using `all_of`, `any_of`, and `not`, plus `InstAlias` cases that force alias-condition emission. Integration role: proves the same predicate AST is lowered consistently into feature-bit tests and alias condition arrays. Risk/study note: precedence and grouping are the core hazard; the `CHECK`s show the required parenthesization.

## `sources/llvm-project/llvm/test/TableGen/AsmPredicateCombiningRISCV.td`
Purpose: the RISC-V compressor analogue of the previous test, validating combined `AssemblerPredicate` handling in `CompressPat` emission. Important symbols are `BigInst`, `SmallInst1..5`, and `CompressPat` rules guarded by `AsmPred1..3`. Role: guards compressor-side feature checks in `compressInst`, `uncompressInst`, and `isCompressibleInst`. Risk/study note: this catches divergence between assembler predicate lowering and RISC-V-specific compression predicates.

## `sources/llvm-project/llvm/test/TableGen/AsmVariant.td`
Purpose: tests assembly parser variant routing via `AsmVariantName`. Key configuration is target-level `AssemblyParserVariants = [Foo..., Bar...]`, instruction `foo` with `AsmVariantName = "Foo"`, and alias `BarAlias` with `"Bar"`. Role: ensures matcher tables are split per variant and aliases land in the correct table. Risk/study note: variant-name string matching is the fragile part.

## `sources/llvm-project/llvm/test/TableGen/AsmWriterPCRelOp.td`
Purpose: checks asm-writer selection of `printOperand` vs PC-relative-specific printing based on operand type. Key defs are `IntOperand`, `PCRelOperand` (`OperandType = "OPERAND_PCREL"`), and instructions `foo`/`bar`. Integration role: validates that only PC-relative operands use `printOperand(MI, Address, ...)`. Risk/study note: this guards printing ABI, not instruction semantics.

## `sources/llvm-project/llvm/test/TableGen/BigEncoder.td`
Purpose: regression for emitter generation when instruction encodings exceed 64 bits (`bits<65> Inst`). Key instructions `foo`, `bar`, and `biz` map sliced immediate fields into various bit positions; `CHECK`s verify `insertBits`/`extractBitsAsZExtValue` logic. Role: exercises encoder codegen for large APInt-backed instruction values. Risk/study note: offset handling and multipart field extraction are the main failure points.

## `sources/llvm-project/llvm/test/TableGen/BitOffsetDecoder.td`
Purpose: decoder-side counterpart to `BigEncoder`, verifying correct bit extraction and shifting for immediates with offsets and multipart layouts. Important defs are `foo`, `bar`, `biz`, and `baz`, where `baz` also uses a custom `DecoderMethod`. Role: validates `fieldFromInstruction` emission and shift offsets in disassembler code. Risk/study note: custom decoder operands must still receive the correctly reconstructed raw value.

## `sources/llvm-project/llvm/test/TableGen/BitsInit.td`
Purpose: positive coverage for TableGen bit-initializer syntax and evaluation. Important cases include nested bit lists, binary literals, partial `let` assignments into `bits<>`, int conversion from `bits<>`, and expression reuse (`!eq` on a bit field). Role: documents canonical folding behavior of bit initializers. Risk/study note: the duplicate local name `c` is intentional here as part of parser/evaluator behavior visible in the output.

## `sources/llvm-project/llvm/test/TableGen/BitsInitErrors.td`
Purpose: negative tests for bit-initializer length/type mismatches and unresolved casts. Key failures include oversized RHS for `bits<2>`, undersized RHS for larger `bits<>`, and unresolved `!cast<bit>(3)` from `bits<1> D7 = { 3 }`. Role: fixes error wording and source-location behavior. Risk/study note: this test is about diagnostic quality as much as semantic rejection.

## `sources/llvm-project/llvm/test/TableGen/BitsInitOverflow.td`
Purpose: ensures integer-to-`bits<>` initialization is not silently truncated. The sole case `bits<2> X = 5` must remain unresolved and error. Role: protects against unsafe narrowing in constant folding. Study note: this is a minimal overflow regression.

## `sources/llvm-project/llvm/test/TableGen/CMakeLists.txt`
Purpose: CMake entry for the `llvm/test/TableGen` lit suite. Important configuration is `add_lit_testsuite(check-llvm-tablegen ...)` with dependencies on `${LLVM_TEST_DEPENDS_COMMON}` and `llvm-tblgen`. Integration role: wires these `.td` tests into the LLVM test runner. Risk/study note: changes here affect suite discovery, not TableGen semantics.

## `sources/llvm-project/llvm/test/TableGen/CPtrWildcard.td`
Purpose: SelectionDAG isel test for `cPTR` wildcard/value-type overloading on capability pointers. Key symbols are `my_cap_ty` with `VT = cPTR`, intrinsic `int_cap_get_length`, capability register classes `C64s`/`C128s`, and two `Pat` rules lowering to `C64_TO_I64` / `C128_TO_I64`. Role: ensures matcher emission can distinguish `c64` vs `c128` on an overloaded intrinsic. Risk/study note: this is ABI-relevant for targets with capability pointer types.

## `sources/llvm-project/llvm/test/TableGen/CStyleComment.td`
Purpose: parser smoke test for multiline and nested C-style comments. The only real symbol is `def x;`, which must survive comment stripping. Role: guards lexer robustness. Study note: no backend generation is involved.

## `sources/llvm-project/llvm/test/TableGen/ClassInstanceValue.td`
Purpose: validates that values from class-valued parameters are fully resolved through nested fields. `Struct<i>` computes `I` and `J`, `Class<Struct s>` reads `s.J`, and `defm` instantiates through a multiclass. Role: protects constant evaluation across class instances. Risk/study note: the `CHECK-NOT` prevents leaking unresolved expressions like `!shl(I, 1)`.

## `sources/llvm-project/llvm/test/TableGen/CodeGenSchedule-duplicate-instrw.td`
Purpose: negative test for overlapping `InstRW` scheduling definitions. Important symbols are `WriteA`, `WriteB`, and two identical `(instrs COPY)` matches under `NoSchedModel`. Role: ensures the subtarget scheduler backend rejects ambiguous write-resource mappings with useful notes. Study note: this is a pure diagnostics guard.

## `sources/llvm-project/llvm/test/TableGen/Common/GlobalISelEmitterCommon.td`
Purpose: shared boilerplate for GlobalISel emitter tests. It defines a minimal target, scalar/FP/vector register classes, a pointer type `p0`, and helper instruction class `I`. Integration role: reusable substrate for multiple GlobalISel tests so they can focus on combiner/emitter behavior. Risk/study note: `Namespace = "MyTarget"` is the main convention shared across dependent tests.

## `sources/llvm-project/llvm/test/TableGen/Common/RegClassByHwModeCommon.td`
Purpose: common register and instruction scaffolding for hardware-mode-sensitive register-class tests. Key pieces are `MyReg`, `MyClass`, `XRegs`, `YRegs`, and `TestInstruction` with simple 16-bit encoding fields. Role: provides stable register-class definitions for downstream hwmode tests. Study note: this file itself does not define modes, only common classes/instructions.

## `sources/llvm-project/llvm/test/TableGen/Common/RegisterByHwModeCommon.td`
Purpose: shared setup for `RegisterByHwMode` / `RegClassByHwMode` testing with a reduced RISC-V-like pointer-mode matrix. Important symbols include `HwMode` defs (`XPtr64`, `YPtr32`, `YPtr64`), mode-dependent value types (`PtrVT`), reg infos, `PtrRC`, `PtrRegOperand`, and `NullReg`. Role: encodes cross-product mode behavior for pointer registers and sizes. Risk/study note: size comes from `RegInfos`, so mismatches between VT and reg info would be a likely failure mode.

## `sources/llvm-project/llvm/test/TableGen/Common/reg-with-subregs-common.td`
Purpose: large shared generator for subregister/tuple stress tests. Key machinery is `Indexes<N>`, auto-generated `sub#` and composed subreg indices with `CoveringSubRegIndices`, 256 scalar regs, and tuple classes from `GPR64` through `GPR1024`. Role: produces dense tuple/subreg topologies for downstream register-info tests. Risk/study note: the heavy use of `foreach`, `foldl`, `decimate`, and optional namespace wrapping makes this a good study file for complex TableGen metaprogramming.

## `sources/llvm-project/llvm/test/TableGen/CompressInstEmitter/suboperands.td`
Purpose: exercises `CompressPat` handling when operands are composite (`MIOperandInfo`) and when source/destination shapes differ between compressed and uncompressed forms. Important defs are `MemOpnd`/`MemOpndC`, immediates `simm6`/`simm12`, and three `BigInst`/`SmallInst` pairs. Role: validates operand validation helpers plus correct operand flattening/repacking in compress, uncompress, and machine-level compressibility checks. Risk/study note: suboperand ordering is the central hazard.

## `sources/llvm-project/llvm/test/TableGen/CompressWriteLatencyEntry.td`
Purpose: verifies schedule-table compression for write-latency and read-advance entries. Key defs are writes `Write_A/B/C`, read `Read_D`, `InstRW` mappings, and `ReadAdvance<Read_D, 1, [Write_B]>`. Role: ensures subtarget emission deduplicates latency entries and attaches them to sched classes correctly. Study note: it explicitly covers `ReadAdvance` records that do not implicitly inherit from `SchedRead`.

## `sources/llvm-project/llvm/test/TableGen/ConcatenatedSubregs.td`
Purpose: register-info regression for inferred subregister relations across concatenated tuples and mixed explicit/composed subreg indices. Important pieces are `sub0..2`, `ssub0..4`, `DRegs`, `Dtup2`, `Stup2`, and `Stup5`. Role: checks inferred index offsets/sizes plus generated subregs on higher-order tuple registers like `S9_S10_S11_S12_S13`. Risk/study note: this is a good reference for how TableGen infers composite subregs from tuple layouts.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking.inc`
Purpose: shared fixture for asm-writer constraint diagnostics. It defines a tiny target, two registers, a register class, a base `Encoding`, and `TestInstructionWithConstraints<cstr>` with two defs/two uses and string `Constraints`. Role: isolates constraint parser behavior for the following negative tests. Study note: hardware encoding is reduced to 1 bit so operand identities stay simple.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking1.td`
Purpose: checks rejection of an unrecognized constraint operator (`~`). It instantiates `Foo` with `"$dest1 ~ $src2"`. Role: locks in the diagnostic text for unknown constraint syntax.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking2.td`
Purpose: checks malformed `@earlyclobber` syntax. The only test case is `@earlyclobber ` with no operand. Role: preserves parser validation for special constraint forms.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking3.td`
Purpose: checks that tie constraints require whitespace around `=`. `"$dest1=$dest2"` must be rejected as unrecognized. Role: locks down the tokenizer/grammar boundary.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking4.td`
Purpose: rejects tying two output operands together. The failing string is `"$dest1 = $dest2"`. Role: enforces semantic rules beyond pure parsing.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking5.td`
Purpose: rejects tying two input operands together via `"$src1 = $src2"`. Role: complements the previous output-output case with input-input validation.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking6.td`
Purpose: rejects multiple operands tied to the same destination (`$dest1 = $src1, $dest1 = $src2`). Role: ensures one-to-one tie relationships.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking7.td`
Purpose: rejects multiple constraints attached to the same operand (`$src1` tied twice). Role: guards the constraint bookkeeping model.

## `sources/llvm-project/llvm/test/TableGen/ConstraintChecking8.td`
Purpose: checks that only the exact token `=` is recognized as a tie operator. The five conditional cases cover `!=`, `==`, missing lhs/rhs, and bare `=`. Role: hardens constraint tokenization and diagnostics.

## `sources/llvm-project/llvm/test/TableGen/DAGDefaultOps.td`
Purpose: tests `OperandWithDefaultOps` in SelectionDAG pattern emission. Key defs are `OptionalIntOperand` defaulting to `(i32 0)`, instruction family `RRI`, explicit `Pat` rules for `AddRRI`, and pattern-carrying `SubRRI`/`MulRRI`/`MulIRR`. Role: ensures missing operands inject default immediates during matcher generation, both in explicit `Pat` and instruction-embedded `Pattern`. Risk/study note: operand order variation in `MulIRR` shows defaults are positional.

## `sources/llvm-project/llvm/test/TableGen/DFAPacketizer.td`
Purpose: tests DFA packetizer resource-index mapping across processor itinerary models. Key symbols are functional units `FU0/FU1`, itinerary classes `OP0/OP1`, itinerary list `Itin`, and both `ProcessorModel` and old-style `Processor` records. Role: ensures generated packetizer code can translate `ProcID` to the right resource table index. Study note: this is about model plumbing, not packetization legality itself.

## `sources/llvm-project/llvm/test/TableGen/Dag.td`
Purpose: general parser/evaluator coverage for DAG values. It exercises substitution of ints and class-valued defs into dags, field access like `F.TheOp`, and named DAG operands. Role: documents how TableGen resolves DAG operators and operands through template parameters. Risk/study note: named operands without a node become `?:$name`, which is explicitly checked.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/AsmPredicateCondsEmission.td`
Purpose: regression for decoder emission when a plain `Predicate` and an `AssemblerPredicate` coexist. The key case is `foo` with `Predicates = [Pred1, Pred2]`, where only `Pred2` has an assembler condition. Role: ensures the disassembler emits a valid condition instead of malformed code like `( && Cond2)`. Study note: only assembler predicates should contribute to decode gating.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterBitwidthSpecialization.td`
Purpose: compares default decoder generation with `-specialize-decoders-per-bitwidth` and optional function-table dispatch. Important symbols are `Instruction8Bit`, `Instruction16Bit`, and `Inst0..3`, whose operand counts drive multiple decoder cases. Role: verifies table shape, per-bitwidth `DecodeIdx` numbering, specialized `decodeToMCInst` signatures, and the optional decode-function table. Risk/study note: this is backend-structure validation rather than decode semantics.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterFnTable.td`
Purpose: checks `-use-fn-table-in-decode-to-mcinst` for a fixed-width decoder. `Inst0..3` create four decode cases, and `CHECK`s require separate `decodeFn_N` helpers plus a `decodeFnTable[]` dispatch. Role: guards an alternative control-flow shape for disassembler codegen. Study note: useful when inspecting code-size vs switch-based decode changes.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/InvalidEncoding.td`
Purpose: negative tests for mismatches between declared instruction `Size` and actual `Inst`/`SoftFail` coverage. The three conditional cases cover extra nonzero bits past size and too-few bits specified for the size. Role: enforces encoding completeness/consistency in the decoder backend. Risk/study note: this protects binary-tooling correctness directly.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/MultiOps.td`
Purpose: validates decoder rules for operands with `MIOperandInfo`. It distinguishes illegal cases (complex operand without custom decoder, or complex operand with both custom decoder and named sub-ops) from a valid case. Role: keeps decoder operand-lowering rules strict and diagnosable. Study note: the test is partly a crash regression.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/VarLenDecoder.td`
Purpose: tests variable-length instruction DAG encodings and decoder emission. Key pieces are memory operands with sub-ops, custom per-slice decoders, `FOO16`/`FOO32` variable-length `Inst` dags, and the generated `InstrLenTable`. Role: ensures decoder tables encode instruction length, can “make up” enough bits before checking/decoding, and reconstruct mixed decoded/custom-decoded operands correctly. Risk/study note: this is one of the more ABI-sensitive decoder tests here.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/additional-encoding.td`
Purpose: checks `AdditionalEncoding` support in the disassembler. `NOP` has one primary encoding and three additional encodings; `SHIFT0..3` share the same high-level opcode region but use nonzero payloads and a custom `ShAmtOp` decoder. Role: ensures additional encodings become extra decode-table cases without duplicating instruction semantics. Study note: `hasCompleteDecoder = false` on `ShAmtOp` keeps decode fallback behavior relevant.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/big-filter.td`
Purpose: regression for 128-bit decoder filters containing a full 64-bit all-ones case. `I1` and `I2` differ in low 64 bits and bit 127. Role: ensures large switch/filter constants are serialized correctly into the decoder table. Risk/study note: this targets table encoding edge cases, not instruction semantics.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/conflict.td`
Purpose: negative test for decode conflicts when two instructions share identical encodings. `A/B` collide for 32-bit reg class, `C/D` collide for 64-bit reg class. Role: requires conflict visualization and final “Decoding conflict encountered” failure. Study note: the pretty-printed bitmask output is part of the contract.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/large-islands.td`
Purpose: tests decoder emission for large fixed-bit “islands” in wide instructions. `IAdd` sets `Inst{127...20} = 0xdeadbeef`, forcing large `OPC_CheckField` ranges in a 128-bit instruction. Role: guards correct chunking/serialization of long contiguous field checks. Study note: good reference for how high-bit fixed fields are emitted.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/operand-decoder.td`
Purpose: detailed regression for operand reconstruction paths in the disassembler. `I` defines operands with zero/nonzero initializers and one or two variable slices, and `CHECK`s verify the generated `tmp` accumulation. Role: documents how TableGen builds immediates from split fields while preserving initializer bits. Risk/study note: this is effectively the decoder analogue of bitfield lowering semantics.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-1.td`
Purpose: crash-regression/diagnostic test for named sub-args on an operand that has no sub-operands. The failing pattern is `(RC $r):$op`. Role: ensures the decoder reports a clear arity mismatch instead of crashing.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-2.td`
Purpose: similar crash-regression for a custom operand with no declared sub-operands receiving a named sub-arg. The operand is `(CustomOp $i):$op`. Role: keeps sub-arg validation strict and safe.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission.td`
Purpose: tests fallback decoding when a more specific instruction has an incomplete custom decoder. `InstB` is narrower than `InstA` and has `hasCompleteDecoder = 0`. Role: ensures the decoder table uses `OPC_Scope`/fallback and emitted decoder failures set `DecodeComplete = false` so more general matches can be tried. Risk/study note: incomplete custom decoders are the key semantic knob.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission2.td`
Purpose: variant of the previous fallback test where both candidate instructions use incomplete custom decoders and partially overlap. Role: ensures ordering/scoping of the decode table still prefers the more specific pattern first while preserving retry behavior. Study note: this is about pattern specificity heuristics plus fallback semantics.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission3.td`
Purpose: tests the same fallback mechanism when incompleteness comes from an operand decoder (`InstBOp`) rather than an instruction-level decoder. Role: ensures operand decode failures also mark `DecodeComplete = false` and allow fallback to a more general instruction. Risk/study note: operand decoder completeness matters to table control flow.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission4.td`
Purpose: large-instruction version of fallback decoding with bit positions above 255. `InstA` and `InstB` place distinguishing bits in `Inst{509-502}` of a 512-bit word. Role: validates encoding of `OPC_CheckField` / extraction operands for large start offsets while still supporting fallback scopes. Study note: this protects very wide ISA decoders.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-1.td`
Purpose: tests priority heuristics for variable-length decoder conflicts between 1-byte and 2-byte patterns. `I8_0/I8_1` and `I16_0..2` overlap if the decoder reads too far too early. Role: ensures the table first discriminates short encodings before touching later bytes. Risk/study note: this is about safe lookahead in variable-length decode.

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-2.td`
Purpose: negative test for pretty-printing variable-length decoding conflicts. Multiple 8/16/24-bit patterns overlap, and the `CHECK`s verify aligned conflict visualization. Role: keeps diagnostics readable for complex var-len conflicts. Study note: purely diagnostic, but important for backend debugging.

## `sources/llvm-project/llvm/test/TableGen/DefmInherit.td`
Purpose: tests `defm` inheritance and `let` scoping across multiclass instantiations. `t` and `s` define members with overridden `bar`; outer `let zing = 4 in defm BAZ ...` checks inherited field injection. Role: documents how multiclass-generated defs pick up enclosing `let` values. Study note: the repeated `zing = 4` checks ensure scope is limited to the intended `defm`.

## `sources/llvm-project/llvm/test/TableGen/DefmInsideMultiClass.td`
Purpose: verifies nested `defm` expansion inside multiclasses. `basic_s` and `basic_p` each instantiate `basic_r`, and `defm ADD` / `SUB` multiply that structure. Role: checks name generation and expansion count. Study note: the `CHECK-NOT` prevents duplicate unexpected expansions.

## `sources/llvm-project/llvm/test/TableGen/DuplicateFieldValues.td`
Purpose: tests `InstrMapping` generation when multiple mappings reuse the same value column (`"A"`). Key defs are `getAFormFrom*Form` mappings and form-tagged instructions `A0..E0`. Role: ensures repeated value-column usage does not duplicate generated enums or helper artifacts. Study note: includes minimal target boilerplate only to satisfy `-gen-instr-info`.

## `sources/llvm-project/llvm/test/TableGen/DuplicateProcessorFeatures.td`
Purpose: warning tests for duplicate processor features and tune features. `P0` duplicates `FeatureA`; `P1` duplicates `FeatureB` in tune features and repeats `FeatureC` across feature/tune-feature sets. Role: keeps subtarget diagnostics informative without rejecting the processor records outright. Study note: useful for CPU-model hygiene.

## `sources/llvm-project/llvm/test/TableGen/FastISelEmitter.td`
Purpose: regression for FastISel table generation with overlapping predicates and ignored instructions. Important defs are `ADD`, `ADD_M`, predicate `HasA`, and `FastISelShouldIgnore = 1` on the narrower-register-class variant. Role: ensures ignored instructions do not create duplicate predicate errors in FastISel emission. Risk/study note: this is a generator de-duplication test.

## `sources/llvm-project/llvm/test/TableGen/FieldAccess.td`
Purpose: tests nested field access and casts through class-typed fields. `Bli` stores a `Bla`, then `b` and `c` read `a.bla.blu` via explicit cast and direct dotted access. Role: validates object-field resolution across def instances. Study note: both access paths must resolve identically.

## `sources/llvm-project/llvm/test/TableGen/ForeachList.td`
Purpose: parser/evaluator test for `foreach` over explicit and computed lists. It defines registers `R#i`/`F#i`, then iterates over `Defs.a` and `!listconcat(Defs.a, Defs.b)`. Role: documents list iteration, name concatenation, and field substitution semantics. Study note: good minimal example of list-driven record generation.

## `sources/llvm-project/llvm/test/TableGen/ForeachLoop.td`
Purpose: covers `foreach` over numeric ranges, explicit lists, and mixed range sets like `{0...3,9...7}`. Role: verifies expansion order, reverse ranges, anonymous defs, and that concatenated names are fully resolved. Study note: the `CHECK-NOT: !strconcat` confirms name synthesis is folded before output.

## `sources/llvm-project/llvm/test/TableGen/ForwardRef.td`
Purpose: smoke test for forward references and repeated forward declarations. It declares `class foo;` twice, uses `foo` in `baz`, then defines `foo`. Role: ensures class references can be resolved after later definitions. Study note: intentionally minimal and parser-centric.

## `sources/llvm-project/llvm/test/TableGen/GenTags.td`
Purpose: tests `--gen-ctags` emission for class declarations and definitions. Two `class A` forms must both be emitted with correct file/line metadata. Role: protects tooling integration rather than backend codegen.

## `sources/llvm-project/llvm/test/TableGen/GeneralList.td`
Purpose: simple parser coverage that `list<T>` works for multiple element types (`int`, `string`). Role: baseline type-system sanity test. Study note: no `CHECK`s because success is enough.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/Inputs/test-intrinsics.td`
Purpose: shared intrinsic fixtures for combiner tests. It defines plain, side-effecting, convergent, and convergent+side-effecting intrinsics with simple signatures. Integration role: lets downstream combiner tests verify intrinsic opcode selection and flag propagation. Study note: attribute differences are the key axis.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-errors.td`
Purpose: negative coverage for GlobalISel combiner builtins `GIReplaceReg` and `GIEraseRoot`. The file checks parse errors, builtin placement restrictions, operand-count validation, and semantic constraints like only replacing registers defined by the root. Role: hardens builtin DSL parsing and rule validation. Risk/study note: these builtins have stricter semantics than ordinary MIR patterns.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/builtin-pattern-parrsing.td`
Purpose: parse-stage introspection for builtin patterns. It stops after parsing and checks the internal dump for a `GIReplaceReg` apply root and a `GIEraseRoot` apply pattern. Role: documents the combiner parser’s IR model for builtins, including operand tables. Study note: despite the filename typo, the content is about parse structure, not runtime emission.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-eraseroot.td`
Purpose: verifies match-table emission for a rule whose only action is `GIEraseRoot`. Key rule `Test0` matches `G_STORE` and must lower to `GIR_EraseRootFromParent_Done`. Role: confirms builtin lowering into the generated matcher bytecode. Study note: this is the simplest end-to-end `GIEraseRoot` emission case.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/builtins/match-table-replacerreg.td`
Purpose: end-to-end emission test for `GIReplaceReg`, both replacing a matched root def and replacing a temp defined by the root. Important rules are `ReplaceMatched` and `ReplaceTemp`. Role: checks matcher actions like `GIM_CheckCanReplaceReg`, `GIR_ReplaceReg`, `GIR_ReplaceRegWithTempReg`, and surrounding temp-reg creation. Risk/study note: register replacement legality is encoded in the table, not deferred entirely to runtime.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-cxx.td`
Purpose: validates interaction between MIR patterns and custom C++ match/apply code. The rules cover one/two custom match predicates, pure custom apply sequences, and `combine(...)` shorthand. Role: ensures custom predicates get IDs, custom actions preserve evaluation order, and match-table entries dispatch to the right apply handler. Study note: this file is the main reference for C++ hook lowering.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-hoisting.td`
Purpose: regression that shared predicates using `GIM_CheckIsSameOperandIgnoreCopies` are not incorrectly hoisted out of leaf rule matchers. `SharedPreds0` and `SharedPreds1` look similar but depend on different recorded instructions. Role: prevents runtime crashes from referencing “other MI” state before it exists. Study note: the emitted table intentionally duplicates the predicate in each rule branch.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-imms.td`
Purpose: checks immediate handling in combiner matching and emission. It distinguishes raw immediates, implicit `G_CONSTANT` building, and typed constant-immediate (`CImm`) emission. Role: verifies `GIM_CheckConstantInt8`, `GIM_CheckLiteralInt`, `GIR_AddImm8`, `GIR_BuildConstant`, and `GIR_AddCImm` selection. Risk/study note: constant-like things are represented differently depending on opcode and context.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-intrinsics.td`
Purpose: end-to-end combiner emission for intrinsic patterns. `IntrinTest0` rewrites one intrinsic into two, while `SpecialIntrins` checks opcode selection for convergent and side-effecting intrinsic forms plus memoperand merging. Role: ensures combiner emission understands intrinsic IDs and picks correct GenericISel opcodes (`G_INTRINSIC`, `G_INTRINSIC_W_SIDE_EFFECTS`, convergent variants). Study note: this is ABI-relevant for preserving side-effect/convergence semantics.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-miflags.td`
Purpose: tests matching and rewriting `MIFlags` in combiner rules. `MIFlagsTest` matches a `G_ZEXT` with required and forbidden flags, then emits a `G_MUL` copying, setting, and unsetting flags. Role: validates both predicate-side flag tests and apply-side `GIR_CopyMIFlags`/`GIR_SetMIFlags`/`GIR_UnsetMIFlags`. Risk/study note: this is correctness-critical for fast-math-like flags.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-operand-types.td`
Purpose: checks type-constrained operands in combiner match/apply patterns. The rule mixes `i8`, `i32`, and `i64`, requiring root checks, temp-register types, and operand sharing across matched instructions. Role: ensures typed operands become explicit type predicates and typed temp-register creation in emitted tables. Study note: useful for seeing how `GILLT_*` IDs are assigned in actions.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-patfrag-root.td`
Purpose: tests combiner pattern fragments with multiple alternatives, where the fragment’s root can be any of several instructions. `MatchFooPerms` has three alternatives involving `G_ZEXT`, `G_TRUNC`, and `G_FPEXT`; `Test0` applies the same rewrite from each. Role: ensures patfrag-root permutations are expanded into separate rule instances with correct rooted instructions. Risk/study note: root selection inside patfrags directly impacts matcher explosion.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-permutations.td`
Purpose: large stress test for permutation expansion when multiple patfrags each have multiple alternatives and C++ predicates refer to bound operands. `MatchFooPerms` alternatives across `a`, `b`, and `c` produce many generated C++ predicate IDs and matcher branches. Role: validates deterministic permutation enumeration, correct operand remapping per alternative, and safe folding checks. Risk/study note: compile-time explosion is the main risk; this file documents the emitted shape.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-temp-defs.td`
Purpose: verifies that apply-created temporary registers are marked with `RegState::Define` in emitted actions. `Test0..2` cover temp defs in root and non-root instructions. Role: protects generated MIR correctness for multi-def/new-reg apply patterns. Study note: this is a subtle but essential register-state invariant.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-typeof.td`
Purpose: tests `GITypeOf` propagation from matched operands into apply-side temp regs and typed constants. `Test0` matches `G_MUL $dst, $src, -1` and emits a typed zero/temp constant plus `G_SUB`. Role: ensures type recording during matching can be reused by later actions. Risk/study note: wrong type propagation here would create malformed Generic MIR.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-variadics.td`
Purpose: validates variadic operand matching and reuse in the combiner DSL. It covers exact-arity rules, `GIVariadic<2,4>` range matching, custom C++ access to remaining operands, and `GIR_CopyRemaining` in apply patterns. Role: ensures variadic operand groups are represented consistently in both matcher predicates and emitted actions. Study note: this is the main reference for variadics in combiner rules.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table.td`
Purpose: broad end-to-end combiner test covering opcode gating, feature predicates, custom match/apply C++, `GIDefMatchData`, in-out instruction rewrites, immediate matching, patfrags, and `wip_match_opcode`. Role: acts as a composite regression for generated matcher structure (`canMatchOpcode`, `tryCombineAll`, custom actions, and match-table layout). Risk/study note: because it spans many features, it is a good entry point for understanding the combiner backend’s contract.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/misc/redundant-combine-in-list.td`
Purpose: warning regression for duplicate combine rules in a combiner/group list. `Foo` appears directly and through `FooBar`. Role: ensures the emitter skips repeated processing instead of crashing or duplicating output. Study note: this guards rule list hygiene.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/operand-types.td`
Purpose: parse-stage dump test for operand typing in combiner rules and patfrags. It covers typed machine operands, `GITypeOf` in apply patterns, and variadic typed operands. Role: documents the parser IR before emission, especially operand tables and patfrag alternatives. Study note: useful when debugging type inference rather than bytecode generation.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/patfrag-errors.td`
Purpose: negative tests for `GICombinePatFrag`. It covers permutation explosion, unbound inputs, invalid/out-of-root outputs, nested patfrags, duplicate parameters, inconsistent definitions across alternatives, bad immediate/machine-operand arguments, MIFlags misuse, and unsupported apply/root uses. Role: hardens patfrag parsing, typing, reachability, and API contracts. Risk/study note: this file defines the edge conditions for reusable combiner fragments.

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-errors.td`
Purpose: broad negative suite for `GICombineRule` parsing and validation. It checks missing roots, misleading apply roots, illegal C++ roots, bad operand counts, multiple defs, unreachable patterns, illegal `wip_match_opcode` usage, invalid immediate syntax, typed/untyped new regs, named-immediate misuse, MIFlags misuse, mixed C++/pattern applies, match-data restrictions, and malformed `combine` shorthands. Role: this is the main semantic firewall for the combiner DSL. Study note: if a combiner rule fails unexpectedly, this file is the best visible catalog of intended parser/emitter diagnostics.
