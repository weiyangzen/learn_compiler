## `sources/llvm-project/llvm/unittests/IR/VFABIDemanglerTest.cpp`
- Purpose: exhaustive unit coverage for `llvm/IR/VFABIDemangler.h` and related VFABI helpers. It validates demangling, `VFInfo` population, synthesized vector `FunctionType`s, attribute string handling, and variant lookup on calls.
- Important symbols/configuration: `VFABIParserTest` centralizes `invokeParser`, `isMasked`, and `getFunctionType`; shared expected types (`FTyMaskVLen2_i32`, `FTyNoMaskVLen2_i32`, `FTyMaskedVLA_i32`) encode canonical signatures. Tests cover ISA tokens (`n/s/b/c/d/e/_LLVM_/unknown`), fixed vs scalable VFs, masking, linear/uniform params, alignment suffixes, vector-name overrides, and unsupported type rejection.
- Dependencies/integration/risk/study notes: depends on IR parsing (`parseAssemblyString`, `parseType`), `VFABI::tryDemangleForVFABI`, `VFABI::createFunctionType`, `VFDatabase::getMappings`, and LLVM attribute plumbing. This file is effectively the executable spec for mangling grammar and vector-function ABI metadata; it is brittle to grammar or type-lowering changes, especially scalable-vector inference and struct-return support.

## `sources/llvm-project/llvm/unittests/IR/VPIntrinsicTest.cpp`
- Purpose: validates the VP intrinsic registry and API surface, including declaration synthesis, opcode/intrinsic round-trips, mask/VL parameter positions, reducibility classification, and `canIgnoreVectorLengthParam`.
- Important symbols/configuration: `createVPDeclarationModule()` manufactures a synthetic module declaring a broad VP intrinsic corpus across arithmetic, reductions, memory ops, conversions, compares, and experimental intrinsics. Macro-driven tests over `llvm/IR/VPIntrinsics.def` check scope pairing and registration completeness.
- Dependencies/integration/risk/study notes: exercises `VPIntrinsic`, `VPReductionIntrinsic`, `Intrinsic::ID`, `ISD::NodeType`, and assembler parsing. It ties tablegen/`.def` metadata to runtime query APIs; any new VP intrinsic, changed signature, or mask/VL convention must update this synthetic module or the round-trip assertions.

## `sources/llvm-project/llvm/unittests/IR/ValueHandleTest.cpp`
- Purpose: behavioral tests for LLVM value handle classes: `WeakVH`, `WeakTrackingVH`, `AssertingVH`, `CallbackVH`, `PoisoningVH`, and debug-only `TrackingVH`.
- Important symbols/configuration: the fixture builds a constant and a transient `BitCastInst`; tests cover equality/ordering semantics, RAUW following vs non-following behavior, nulling on deletion, move operations, `DenseMap` usability, and death tests under `NDEBUG` / `LLVM_ENABLE_ABI_BREAKING_CHECKS`.
- Dependencies/integration/risk/study notes: depends on `ValueHandle.h` callback ordering and RAUW/deletion machinery. The most integration-heavy checks are callback reentrancy (`DestroyingOtherVHOnSameValueDoesntBreakIteration`, `AssertingVHCheckedLast`) and recovery during deletion; these protect iterator stability and destruction order, so regressions here are subtle and high impact.

## `sources/llvm-project/llvm/unittests/IR/ValueMapTest.cpp`
- Purpose: verifies `ValueMap` semantics as a RAUW/deletion-aware associative container over `Value*`-like keys.
- Important symbols/configuration: typed test suite runs the same scenarios for `Value`, `Instruction`, and `const Instruction` keys. Custom configs (`LockMutex`, `NoFollow`, `CountOps`, `ModifyingConfig`) test mutex locking, disabling RAUW following, callback accounting, and safe self-modification during callbacks.
- Dependencies/integration/risk/study notes: this covers default collision behavior, iterator behavior, range insertion, and lifecycle hooks from `ValueMapConfig`. The callback/self-modification tests are the key safety net; `ValueMap` is easy to break if erase/retarget logic assumes callbacks cannot mutate the map.

## `sources/llvm-project/llvm/unittests/IR/ValueTest.cpp`
- Purpose: tests miscellaneous `Value`, `GlobalVariable`, and printing/slot-tracking behavior, including some C API coverage.
- Important symbols/configuration: checks `setName` shrinking, `isUsedInBasicBlock`, maximum alignment/address-space preservation in `getOrInsertGlobal`, `ModuleSlotTracker` printing and slot numbering, `replaceUsesOutsideBlock` updating debug records, and `GlobalVariable` initializer state through both C++ and `llvm-c/Core.h`.
- Dependencies/integration/risk/study notes: integrates IR parser, debug metadata, slot tracking, and C bindings. `replaceUsesOutsideBlock` is especially important because it asserts that `DbgVariableRecord` users participate in replacement logic; debug-info regressions here are easy to miss without this test.

## `sources/llvm-project/llvm/unittests/IR/VectorTypeUtilsTest.cpp`
- Purpose: unit tests for `llvm/IR/VectorTypeUtils.h` helper functions that transform scalar/aggregate types into vectorized forms and back.
- Important symbols/configuration: covers `toVectorizedTy`, `toScalarizedTy`, `getContainedTypes`, `isVectorizedTy`, and `getVectorizedTypeVF`; tests scalar, fixed/scalable vectorization, homogeneous and mixed literal structs, and `void`.
- Dependencies/integration/risk/study notes: the file documents current support boundaries: only literal, unpacked structs count as vectorized aggregates, and vectorization is structural. If aggregate widening rules expand to named/packed/nested forms, these assertions will need synchronized updates.

## `sources/llvm-project/llvm/unittests/IR/VectorTypesTest.cpp`
- Purpose: validates core vector type construction and size semantics for fixed and scalable vectors.
- Important symbols/configuration: tests `FixedVectorType`, `ScalableVectorType`, base `VectorType::get`, element-count arithmetic, widening/truncation helpers, `getInteger`, `getSubdividedVectorType`, and `DataLayout` size/store/alloc queries.
- Dependencies/integration/risk/study notes: integrates `ElementCount` and `TypeSize` semantics with `DataLayout`. Cross-comparison tests explicitly codify that equal minimum sizes do not make fixed and scalable vectors equivalent, which is a crucial invariant for backends and legality code.

## `sources/llvm-project/llvm/unittests/IR/VerifierTest.cpp`
- Purpose: targeted negative and positive tests for IR verifier diagnostics across control flow, attributes, debug info, cross-module references, atomics, GEP typing, metadata context, and intrinsic signatures.
- Important symbols/configuration: many tests intentionally construct malformed IR after bypassing normal builders (`setOperand`, cross-module references, custom intrinsic decls). Diagnostic matching uses exact or prefix string checks, so verifier wording is part of the contract here.
- Dependencies/integration/risk/study notes: this file sits at the boundary between IR construction APIs and verifier hardening. The most fragile areas are diagnostic text stability and corner-case object construction paths that bypass regular API checks; changes in verifier messages or stricter parser rejection can break tests even when behavior is otherwise acceptable.

## `sources/llvm-project/llvm/unittests/InterfaceStub/CMakeLists.txt`
- Purpose: defines the `InterfaceStubTests` unit-test target for the InterfaceStub subsystem.
- Important symbols/configuration: links `InterfaceStub` through `LLVM_LINK_COMPONENTS`, builds only `ELFYAMLTest.cpp`, and adds `LLVMTestingSupport` as a private dependency for error matchers.
- Dependencies/integration/risk/study notes: minimal build glue, but it shows the test binary is intentionally narrow and depends on shared testing helpers rather than ad hoc error-string handling.

## `sources/llvm-project/llvm/unittests/InterfaceStub/ELFYAMLTest.cpp`
- Purpose: round-trip and failure-path coverage for ELF Interface Stub YAML (`ifs-v1`) parsing and emission.
- Important symbols/configuration: uses `readIFSFromBuffer`, `writeIFSToOutputStream`, `IFSStub`, and `IFSSymbol`; `compareByLine` normalizes comparisons line-by-line for stable diagnostics. Tests cover version handling, required target fields, symbol typing, optional fields (`SoName`, `NeededLibs`, `Warning`, `Size`, `Weak`, `Undefined`), and preserved insertion order on write.
- Dependencies/integration/risk/study notes: integrates YAML I/O, ELF arch enums, and LLVM `Error` utilities. The emitted YAML formatting is part of the asserted behavior here, so serializer formatting changes can cause churn even without semantic regressions.

## `sources/llvm-project/llvm/unittests/LineEditor/CMakeLists.txt`
- Purpose: build definition for `LineEditorTests`.
- Important symbols/configuration: links `LineEditor` and `Support`, and includes only `LineEditor.cpp`.
- Dependencies/integration/risk/study notes: straightforward target wiring; useful mainly for seeing subsystem boundaries and required link components.

## `sources/llvm-project/llvm/unittests/LineEditor/LineEditor.cpp`
- Purpose: smoke tests for history persistence and tab-completion behavior in `llvm::LineEditor`.
- Important symbols/configuration: fixture creates a temporary history file and owns a heap-allocated `LineEditor`. `TestListCompleter` returns canned completions; tests distinguish single completion insertion, multi-completion listing, and longest common prefix insertion.
- Dependencies/integration/risk/study notes: uses filesystem temp-file support and path cleanup. Coverage is intentionally light: it validates API-level completion/action selection, not terminal I/O or interactive editing edge cases.

## `sources/llvm-project/llvm/unittests/Linker/CMakeLists.txt`
- Purpose: declares the `LinkerTests` target.
- Important symbols/configuration: links `AsmParser`, `core`, and `linker`, and builds `LinkModulesTest.cpp`.
- Dependencies/integration/risk/study notes: indicates tests exercise both IR parsing and the linker implementation directly.

## `sources/llvm-project/llvm/unittests/Linker/LinkModulesTest.cpp`
- Purpose: exercises module linking behavior around block addresses, type merging, empty modules, C API linking, metadata movement, and intrinsic remangling.
- Important symbols/configuration: `LinkModuleTest` builds a module containing `BlockAddress` constants in a global initializer; helpers `getExternal`/`getInternal` synthesize simple modules. Notable tests: `MoveDistinctMDs` checks metadata node identity preservation, `RemangleIntrinsics` checks struct-name-based intrinsic name changes across same-context parsed modules.
- Dependencies/integration/risk/study notes: integrates `Linker::linkModules`, `LLVMLinkModules2`, IR parsing, metadata uniquing, and diagnostic handlers. Risks are in context-sensitive type renaming and metadata ownership transfer; these are exactly the sorts of linker bugs that do not show up in simple symbol-only tests.

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/CMakeLists.txt`
- Purpose: build config for AMDGPU MC unit tests.
- Important symbols/configuration: adds include paths into `lib/Target/AMDGPU` source and build trees, links AMDGPU codegen/desc/disassembler/info plus generic MC layers, and builds `Disassembler.cpp` and `DwarfRegMappings.cpp`.
- Dependencies/integration/risk/study notes: unlike many unit targets, this reaches into target-private headers/generated files via include directories, so build-layout assumptions matter.

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/Disassembler.cpp`
- Purpose: smoke and regression tests for AMDGPU disassembly through both the C disassembler API and direct MC-layer construction.
- Important symbols/configuration: fixed triple `amdgcn--amdpal` and CPU `gfx1030`; tests verify decoding of `s_version UC_VERSION_GFX10`, support multiple `MCDisassembler` instances sharing one `MCContext`, and safe behavior when `UC_VERSION_GFX10` is redefined in the symbol table before disassembler init.
- Dependencies/integration/risk/study notes: integrates target initialization, `TargetRegistry`, `MCContext`, `MCInstPrinter`, and stderr warning capture. The UC-version override case documents intentionally unsupported but non-crashing behavior; it is a narrow regression guard for symbolizer/disassembler initialization side effects.

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/DwarfRegMappings.cpp`
- Purpose: checks AMDGPU DWARF register mapping round-trips for wave32 and wave64 modes across multiple triples.
- Important symbols/configuration: one-time target initialization via `std::once_flag`; `createTargetMachine` returns a fully configured target machine with feature strings `+wavefrontsize64` or `+wavefrontsize32`. Tests probe representative encoding ranges for PC, EXEC, scalar, vector, and accumulator registers.
- Dependencies/integration/risk/study notes: depends on `TargetMachine` and `MCRegisterInfo` rather than assembly/disassembly. This is ABI-relevant backend coverage: wrong DWARF mappings break debugger/unwinder interoperability without affecting codegen correctness.

## `sources/llvm-project/llvm/unittests/MC/CMakeLists.txt`
- Purpose: top-level MC unittest build orchestration.
- Important symbols/configuration: recursively adds target-specific subdirectories for built targets, links all configured targets plus DWARF/MC/Object/Support layers, and defines `MCTests` from generic MC test sources.
- Dependencies/integration/risk/study notes: this file shows the split between target-agnostic `MCTests` and target-specific sub-binaries. `LLVM_TARGETS_TO_BUILD` directly controls test surface.

## `sources/llvm-project/llvm/unittests/MC/Disassembler.cpp`
- Purpose: C API smoke tests for generic disassembly on x86 and WebAssembly.
- Important symbols/configuration: initializes all target infos/MC/disassemblers, uses `LLVMCreateDisasm`, and verifies instruction lengths plus pretty-printed output strings for specific byte sequences, including short-jump PC-relative rendering.
- Dependencies/integration/risk/study notes: this is shallow but important API coverage for `llvm-c/Disassembler.h`. Output-string assertions make printer formatting observable; target-specific mnemonic formatting changes will ripple here.

## `sources/llvm-project/llvm/unittests/MC/DwarfDebugFrameCIE.cpp`
- Purpose: regression tests for `.debug_frame` CIE deduplication when per-function return-address registers differ or match.
- Important symbols/configuration: fixture constructs full MC object-streaming state for x86_64 ELF, emits mock functions with `emitCFIStartProc`/`emitCFIReturnColumn`, finalizes object bytes, reopens them as ELF, and parses `.debug_frame` with `DWARFDebugFrame`.
- Dependencies/integration/risk/study notes: deep integration across MC emission, ELF object writing, and DWARF parsing. The central invariant is that `emitCFIReturnColumn` participates in the CIE identity key; if that regresses, unwind/debug consumers silently see wrong RA registers.

## `sources/llvm-project/llvm/unittests/MC/DwarfLineTableHeaders.cpp`
- Purpose: validates emitted `.debug_line` header bytes for DWARF v4 and v5, including `.debug_line_str` emission for v5.
- Important symbols/configuration: the fixture assembles a minimal object via MC streamer APIs, builds a mock line table using `MCDwarfLineTableHeader`, `MCDwarfLineTable::emitOne`, and compares raw section prefixes against expected byte arrays. For DWARF 5 it also checks that `dir` and `file` land in `.debug_line_str`.
- Dependencies/integration/risk/study notes: integrates low-level MC emission with object-file inspection. This is format-sensitive: any header-layout, prologue-length, or line-str encoding change requires deliberate test updates.

## `sources/llvm-project/llvm/unittests/MC/DwarfLineTables.cpp`
- Purpose: unit tests for `MCDwarfLineAddr::encode` under default and custom DWARF line-table parameters.
- Important symbols/configuration: a lazily initialized x86 MC context backs `verifyEncoding`; tests check exact byte encodings for special opcodes, `DW_LNS_advance_line`, `DW_LNS_const_add_pc`, `DW_LNS_advance_pc`, and `DW_LNS_copy`.
- Dependencies/integration/risk/study notes: this is algorithm-level coverage rather than full object emission. Exact opcode bytes are the point, so the file serves as a compact spec for line-delta/address-delta compression rules.

## `sources/llvm-project/llvm/unittests/MC/MCDisassemblerTest.cpp`
- Purpose: tests ordering/priority semantics of `SymbolInfoTy` used by MC disassembly symbol lookup, specifically for XCOFF.
- Important symbols/configuration: six synthetic `SymbolInfoTy` values vary by address, storage mapping class, label-ness, and names. Assertions target `operator<` semantics: address ordering, priority of storage-class-bearing symbols, `XMC_TC0` ordering, and label preference.
- Dependencies/integration/risk/study notes: small but backend-sensitive. If symbol prioritization changes, disassembler annotation quality changes without affecting decode correctness, so this test pins ordering policy.

## `sources/llvm-project/llvm/unittests/MC/MCInstPrinter.cpp`
- Purpose: verifies `MCInstPrinter::formatHex` formatting on signed 64-bit edge cases.
- Important symbols/configuration: x86 target initialization is just a vehicle to obtain an `MCInstPrinter`; test asserts exact formatting for `1`, `INT64_MAX`, and `INT64_MIN`.
- Dependencies/integration/risk/study notes: narrow utility coverage, but it fixes the signed-hex textual contract used in diagnostics and assembly printing.

## `sources/llvm-project/llvm/unittests/MC/StringTableBuilderTest.cpp`
- Purpose: checks `StringTableBuilder` layout and offset behavior for ELF, WinCOFF, and Mach-O variants.
- Important symbols/configuration: tests `finalize` vs `finalizeInOrder`, suffix sharing in ELF (`foobar` subsumes `bar`/`foo`), WinCOFF size-prefix behavior, and Mach-O / Mach-O64 padding plus linked variants’ leading space byte.
- Dependencies/integration/risk/study notes: ABI/binary-tooling relevance is high because exact table contents and offsets are asserted. The ELF sharing behavior is particularly worth studying because offsets need not correspond to insertion order or standalone storage.

## `sources/llvm-project/llvm/unittests/MC/SystemZ/CMakeLists.txt`
- Purpose: build definition for SystemZ MC tests.
- Important symbols/configuration: adds a target-private include directory, links `SystemZ`, parser/disassembler/MC/support layers, and builds lexer plus disassembler tests.
- Dependencies/integration/risk/study notes: like AMDGPU, this target reaches into backend internals and depends on target-specific parser support.

## `sources/llvm-project/llvm/unittests/MC/SystemZ/SystemZAsmLexerTest.cpp`
- Purpose: exercises SystemZ assembler lexing/parsing differences between Linux syntax and z/OS/HLASM-flavored syntax.
- Important symbols/configuration: `SystemZAsmLexerTest` builds a parser stack manually and provides helpers for token/value assertions. Derived fixtures switch triples (`s390x-ibm-linux` vs `s390x-ibm-zos`). Tests cover comment handling, `#/@/$/?` in identifiers, integer/float forms, HLASM `*` comments, current-PC syntax rejection, string/char literal rejection, symbol validity, and z/OS uppercasing of labels.
- Dependencies/integration/risk/study notes: this is parser-policy coverage more than instruction parsing. It documents target-dependent lexer flags and name canonicalization, so it is important for compatibility with existing assembler dialects.

## `sources/llvm-project/llvm/unittests/MC/SystemZ/SystemZMCDisassemblerTest.cpp`
- Purpose: regression test ensuring the SystemZ disassembler sets a comment stream before symbolic operand resolution.
- Important symbols/configuration: builds a minimal `MCDisassembler` in a static context; `SystemZMCSymbolizerTest` overrides `tryAddingSymbolicOperand` and returns success to force the path. The test decodes one `lgrl` instruction and relies on assertion safety.
- Dependencies/integration/risk/study notes: highly targeted integration between disassembler and symbolizer callback sequencing. Its value is mostly in preventing an assert/crash path rather than semantic decode differences.

## `sources/llvm-project/llvm/unittests/MC/TargetRegistry.cpp`
- Purpose: tests generic `TargetRegistry` helpers unrelated to a specific backend.
- Important symbols/configuration: `TargetHasArchType` iterates all registered targets after `InitializeAllTargetInfos`, skipping only `cpp`, and requires a non-`UnknownArch` mapping from LLVM target name to `Triple::ArchType`. `IsValidFeatureListFormat` validates accepted/rejected CPU feature string formats.
- Dependencies/integration/risk/study notes: this file bridges registry metadata with `Triple` naming and feature-list parsing. The format validator tests are pure policy; changing accepted punctuation or whitespace rules will intentionally trip them.

## `sources/llvm-project/llvm/unittests/MC/X86/CMakeLists.txt`
- Purpose: build definition for x86-specific MC tests.
- Important symbols/configuration: links `MC`, `MCDisassembler`, `TargetParser`, `X86Desc`, `X86Disassembler`, and `X86Info`, and builds `X86MCDisassemblerTest.cpp`.
- Dependencies/integration/risk/study notes: shows the x86 test binary is narrowly focused on disassembly-layer behavior.

## `sources/llvm-project/llvm/unittests/MC/X86/X86MCDisassemblerTest.cpp`
- Purpose: validates metadata passed to `MCSymbolizer::tryAddingSymbolicOperand` by the x86 disassembler.
- Important symbols/configuration: `X86MCSymbolizerTest` records operand `Value`, byte `Offset`, `OpSize`, and instruction size. Test cases cover absolute addressing, indexed addressing, RIP-relative displacement normalization, implicit zero displacement size, and operand-size override interactions.
- Dependencies/integration/risk/study notes: this is not about textual decode but about operand annotation fidelity, which downstream symbolic disassembly depends on. Byte-offset/size calculations are easy to regress when instruction-decoder tables change.

## `sources/llvm-project/llvm/unittests/MI/CMakeLists.txt`
- Purpose: defines the `MITests` target for machine-instruction layer tests.
- Important symbols/configuration: links all built targets plus `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `MIRParser`, `Support`, `Target`, and `TargetParser`; currently only `LiveIntervalTest.cpp` is listed.
- Dependencies/integration/risk/study notes: build glue only, but it shows MI tests depend on a much heavier backend/codegen stack than most IR or MC unit targets.
