## `sources/llvm-project/llvm/unittests/CodeGen/CodeGenTestBase.h`
- Purpose: shared `testing::Test` fixture for codegen unit tests that need a `TargetMachine`, analysis managers, `MachineModuleInfo`, MIR parsing, and a loaded `Module`.
- Key symbols: `setUpImpl()` creates the target from triple/CPU/features, registers `Loop/Function/CGSCC/Module/MachineFunction` analyses via `PassBuilder`, and wires `MachineModuleAnalysis`; `parseMIR()` builds a `MIRParser`, parses IR + machine functions, and applies the target datalayout; `getMF()` pulls `MachineFunctionAnalysis` out of `FAM`.
- Dependencies/integration/risks: depends on new-pass-manager analysis registration and MIR parser correctness, so tests using it are sensitive to missing target registration and invalid MIR; failures mostly become `GTEST_SKIP()` or `false`, which keeps fixtures simple but can hide why setup failed unless the caller adds diagnostics.

## `sources/llvm-project/llvm/unittests/CodeGen/DIEHashTest.cpp`
- Purpose: regression tests for DWARF DIE type-signature hashing, checking that LLVM’s `DIEHash::computeTypeSignature` matches expected stable hashes for many DIE shapes.
- Key symbols: fixture owns `BumpPtrAllocator`, string-pool storage, and lazy `TestAsmPrinter`; helpers `getString()` and `getAsmPrinter()` support `DIEString` creation and block-value hashing. Tests build `DIE`, `DIEEntry`, `DIEBlock`, and attributes manually for base types, namespaces, recursion, member pointers, const/reference wrappers, and constant values.
- Dependencies/integration/risks/study notes: heavily coupled to DWARF tag/form semantics and GCC-compatibility expectations encoded as exact `uint64_t` constants; comments explicitly document ignored attrs and one known spec/behavior mismatch (`PtrToMemberDeclDefMisMatch`), making this file a good map of what the hash algorithm treats as semantically relevant.

## `sources/llvm-project/llvm/unittests/CodeGen/DIETest.cpp`
- Purpose: parameterized unit tests for low-level DIE value wrappers (`DIEExpr`, `DIELabel`, `DIEDelta`, `DIELocList`), focusing on encoded size and emission behavior across DWARF32/64 and multiple forms.
- Key symbols: `DIEFixtureBase` creates a `TestAsmPrinter` from `(version, format, form, size)` tuples; each derived fixture prepares the backing value type (`MCExpr`, `MCSymbol`, symbol pair, loclist index). `EXPECT_CALL` validates that emission goes through the expected `MCStreamer` primitive.
- Dependencies/integration/risks: depends on `TestAsmPrinter` and MC-layer mocks rather than serialized object output, so it isolates API contracts cleanly; the parameter matrix documents which forms are expected to size-switch with DWARF format (`DW_FORM_sec_offset`, `strp`) versus stay fixed (`data4`, `addr`).

## `sources/llvm-project/llvm/unittests/CodeGen/DroppedVariableStatsMIRTest.cpp`
- Purpose: MIR-level behavioral tests for `DroppedVariableStatsMIR`, specifically whether deleting debug values should count as dropped variable info after a pass.
- Key symbols: local helpers `createTargetMachine()` and `parseMIR()` build AArch64 machine state from inline MIR/IR text; each test calls `runBeforePass()` / `runAfterPass()` on a `MachineFunction`, then mutates MIR by erasing `DBG_VALUE` and sometimes a scoped instruction.
- Dependencies/integration/risks/study notes: depends on target initialization, MIR parsing, and debug metadata scope relationships (`DISubprogram`, `DILexicalBlock`, `inlinedAt`). The cases encode the intended scope-matching rules: same-scope deletion is not a drop if both die, child scopes can still imply a drop, unrelated scopes should not, and `inlinedAt` identity changes the outcome.

## `sources/llvm-project/llvm/unittests/CodeGen/DwarfStringPoolEntryRefTest.cpp`
- Purpose: validates `DwarfStringPoolEntryRef` against both backing storage modes: full `StringMapEntry<DwarfStringPoolEntry>` and short `DwarfStringPoolEntryWithExtString`.
- Key symbols: tests inspect `getString()`, `getOffset()`, `getIndex()`, `getEntry()`, and equality/inequality; helper `isEntryEqual()` compares raw entry payloads.
- Dependencies/integration/risks: uses allocator-backed `StringMapEntry::create`, so it exercises pointer/reference identity semantics too; `CompareFullAndShort` shows equality is representation-sensitive even when string and payload match, which is important if callers assume value-based comparison.

## `sources/llvm-project/llvm/unittests/CodeGen/GCMetadata.cpp`
- Purpose: checks that `CollectorMetadataAnalysis` produces a `GCStrategyMap` whose map key matches each strategy’s reported GC name.
- Key symbols: `parseIR()` parses a tiny module containing `gc "shadow-stack"` and `gc "erlang"` functions; the test registers loop/function/CGSCC/module analyses with `PassBuilder`, queries `MAM.getResult<CollectorMetadataAnalysis>(*M)`, and iterates both forward and reverse.
- Dependencies/integration/risks: this is a light integration test for new-pass-manager analysis plumbing rather than GC lowering; it confirms map population and iterator behavior, but not strategy contents beyond `getName()` consistency.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CMakeLists.txt`
- Purpose/config: defines the `GlobalISelTests` unittest target and its link components.
- Key configuration: `LLVM_LINK_COMPONENTS` pulls in `${LLVM_TARGETS_TO_BUILD}` plus `AsmParser`, `CodeGen`, `CodeGenTypes`, `Core`, `FileCheck`, `GlobalISel`, `MC`, `MIRParser`, `Support`, `Target`, and `TargetParser`; `add_llvm_unittest` enumerates the test sources compiled into this suite.
- Integration/risk/study notes: this file shows the test suite is intentionally cross-target and depends on MIR parsing plus FileCheck-based textual verification; when adding new tests, link failures usually point to missing component coverage here.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CSETest.cpp`
- Purpose: exercises GlobalISel common-subexpression elimination and builder-driven constant folding via `GISelCSEInfo` and `CSEMIRBuilder`.
- Key symbols: `TestCSE` covers opcode-level deduplication, COPY-on-hit behavior, constant/vector/fp constant reuse, `G_UNMERGE_VALUES`, FP op flags affecting hash keys, observer-backed discovery of non-CSE-built instructions, and immediates in ops like `G_EXTRACT` / `G_SEXT_INREG`; later tests cover config gating (`CSEConfigConstantOnly`), insert-point repair on immediate-next hits, and constant folding for `CTLZ`, `CTTZ`, `ICMP`.
- Dependencies/integration/risks/study notes: built on `AArch64GISelMITest`, `MachineIRBuilder`, and `CheckMachineFunction`; pointer-identity assertions mean these tests are sensitive to builder/CSE internals, especially hashing of flags and vector constant materialization.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CallLowering.cpp`
- Purpose: focused unit test for `CallLowering::setArgFlags` handling of `byref` pointer arguments.
- Key symbols: `TargetCallLoweringTest` subclasses `CallLowering` only to reach the helper; it parses a small IR function `foo(ptr, ptr byref(i32) align(4))`, builds `ArgInfo` for each argument, then checks `isPointer()`, `isByRef()`, and `getByRefSize()`.
- Dependencies/integration/risks: this is purely IR-attribute-to-lowering-flags coverage, not target lowering; because it uses dummy vregs and a null target hook in the base class, it isolates ABI flag derivation from register assignment details.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/ConstantFoldingTest.cpp`
- Purpose: tests generic constant folding helpers and builder behavior in GlobalISel.
- Key symbols: `FoldWithBuilder` confirms `CSEMIRBuilder` and `buildInstr()` fold obvious constant arithmetic and `G_SEXT_INREG`; `FoldBinOp` directly probes `ConstantFoldBinOp` across many integer ops with integer and mixed int/float-bitpattern operands.
- Dependencies/integration/risks/study notes: relies on `mi_match`, `m_ICst`, and `MachineRegisterInfo`; mixed int/float cases show these folders work on underlying APInt payloads rather than type-safe arithmetic, which is a key study point when reading generic opcode folders.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GIMatchTableExecutorTest.cpp`
- Purpose: verifies `GIMatchTableExecutor::fastDecodeULEB128`.
- Key symbols: macro `EXPECT_DECODE_ULEB128_EQ` checks both decoded value and consumed byte count; coverage includes 1-byte values, multi-byte values, large 64-bit values, and encodings with extra padding bytes.
- Dependencies/integration/risks: standalone algorithm test with no target setup; the interesting contract is that decoding stops at the first terminating byte even if the encoding is padded, which matters for match-table bytecode readers.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelAliasTest.cpp`
- Purpose: tests `GISelAddressing::instMayAlias` on GlobalISel memory ops using simple pointer arithmetic and frame indexes.
- Key symbols: `SimpleAlias` covers identical addresses, volatile loads, atomic loads, and invariant-load-vs-store behavior; `OffsetAliasing` checks same-base/different-offset non-overlap vs overlap; `FrameIndexAliasing` distinguishes fixed vs non-fixed stack objects.
- Dependencies/integration/risks/study notes: depends on `MachineMemOperand`, `MachinePointerInfo`, frame info, and MMO flags. The frame-index test encodes a non-obvious rule: two different non-fixed FIs are treated as non-aliasing because final offsets are assigned later, while fixed objects may still alias relative to one another.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelMITest.cpp`
- Purpose: implementation side of shared GlobalISel test fixtures plus ostream printers used by gtest diagnostics.
- Key symbols: `operator<<` for `LLT` and `MachineFunction`; `AArch64GISelMITest::createTargetMachine()` and `AMDGPUGISelMITest::createTargetMachine()` build aggressive-optimization target machines; `getTargetTestModuleString()` for each target emits minimal MIR with live-ins and COPYs to seed tests.
- Dependencies/integration/risks: fixture setup assumes these MIR stubs are enough for downstream builders and analyses; many tests depend on the specific COPY/livein layout here, so modifying stub MIR changes `Copies` indexing across the suite.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelMITest.h`
- Purpose: central test harness for GlobalISel unit tests, bundling LLVM init, MIR parsing, dummy-module construction, copy collection, FileCheck helpers, and target-specialized fixtures.
- Key symbols/configuration: `initLLVM()` registers targets/asm parsers/printers and codegen passes; `parseMIR()`, `createDummyModule()`, `getMFFromMMI()`, and `collectCopies()` are test utilities; `GISelMITest::setUp()` builds `TM`, parses MIR, initializes `MachineIRBuilder`, `MachineRegisterInfo`, `RTLIB::RuntimeLibcallsInfo`, and `LibcallLoweringInfo`; `DefineLegalizerInfo` macro creates local `LegalizerInfo` subclasses.
- Dependencies/integration/risks/study notes: this header is the backbone for most `GlobalISel` tests. The heavy use of global `using namespace llvm` / `MIPatternMatch` and static helpers keeps tests terse but makes them sensitive to shared fixture state, especially `Copies` order and MIR stub assumptions.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/GISelUtilsTest.cpp`
- Purpose: broad unit coverage for GlobalISel utility functions, mainly type lattice helpers and some value-tracking predicates.
- Key symbols: large `LLT` constant set drives `getGCDType()` / `getLCMType()` coverage across scalars, pointers, fixed vectors, scalable vectors, and mixed pointer/scalar element cases; target-backed tests cover `isConstFalseVal()` on AArch64 and `isConstantOrConstantSplatVectorFP()` on AMDGPU.
- Dependencies/integration/risks/study notes: this file is a compact specification of how GlobalISel normalizes type compatibility, especially asymmetries where “original type” is preserved for pointer-ness; the FP splat tests also show accepted producer patterns (`G_FCONSTANT`, `G_BUILD_VECTOR`, `G_CONCAT_VECTORS`) and rejection of implicit-def contamination.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/IRTranslatorBF16Test.cpp`
- Purpose: integration test for `IRTranslator` handling of `bfloat` on AArch64, including the effect of extended `LLT` support.
- Key symbols: local fixture parses IR, creates a `TargetMachine`, enables GlobalISel, runs `TargetPassConfig`, `MachineModuleInfoWrapperPass`, and `IRTranslator` through a legacy PM, then inspects produced `MachineFunction`/`MachineRegisterInfo`.
- Dependencies/integration/risks: toggles global `LLT::setUseExtended(true/false)` and expects success with extended LLT but `FailedISel` without it; because this mutates global type behavior, test ordering/isolation matters conceptually even though the file resets it before rerun.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/InstructionSelectTest.cpp`
- Purpose: regression test for `InstructionSelect` iteration stability when the selector erases earlier, later, and current instructions during selection.
- Key symbols: `EraseMockInstructionSelector` tracks `NumSelected`, stores raw `MachineInstr*` snapshots, and erases instructions in a specific sequence inside `select()`; `TestInstructionSelectErase` injects it into `InstructionSelect` and expects exactly three selections.
- Dependencies/integration/risks/study notes: this is about pass walker robustness, not real pattern selection. The test is intentionally pointer- and ordering-sensitive, so it documents iterator invalidation expectations in `selectMachineFunction()`.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsTest.cpp`
- Purpose: exhaustive behavioral coverage for `GISelValueTracking` known-bits, known-zeroes, sign-bit, sign-bit count, alignment, metadata, power-of-two, and min/max reasoning on scalar values.
- Key symbols: almost every test builds small MIR fragments and then queries `GISelValueTracking` on a copied result register; covered ops include PHIs, casts, logic, shifts, add/sub/mul, compares, selects, merges/unmerges, byte/bit reverse, range metadata, `ASSERT_*`, `SEXT_INREG`, `UBFX/SBFX`, `CTPOP`, `UADDO`, and target-specific AMDGPU intrinsics/load opcodes.
- Dependencies/integration/risks/study notes: this file is effectively a specification for conservative bit reasoning. Many expectations are intentionally not maximal precision, and comments explain why analysis stops on loops, non-generic regs, invalid shifts, unknown metadata widths, or common-bit-only vector/scalar reasoning.

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsVectorTest.cpp`
- Purpose: vector counterpart to the scalar known-bits tests, verifying that vector analysis tracks only bits common to all elements.
- Key symbols: tests cover `signBitIsZero`, `isKnownToBeAPowerOfTwo`, and metadata-driven known-zero reasoning on vector loads/extensions/build-vectors; comments explicitly state many cases are copied from scalar tests but interpreted as common-element facts.
- Dependencies/integration/risks/study notes: depends on the same `GISelValueTracking` machinery but highlights a major semantic constraint: non-splat vectors often lose precision because per-lane differences collapse to intersection-only knowledge; the TODO on vector shift amounts marks an analysis gap still visible in tests.
