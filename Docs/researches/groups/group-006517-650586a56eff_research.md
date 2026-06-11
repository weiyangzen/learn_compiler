## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp`
Implements a Hexagon loop pass that reuses previously computed HVX vector expressions across loop iterations by recognizing PHI-based loop-carried dependence chains (`DepChain`) and replacing a redundant use with a new PHI fed from preheader clones and a backedge value. Key symbols are `HexagonVLCRIterationLim`, `HexagonVectorLoopCarriedReuse{LegacyPass,Pass}`, `findLoopCarriedDeps`, `findValueToReuse`, `reuseValue`, `isEquivalentOperation`, and the large intrinsic-commutativity whitelist; it depends on LoopSimplify/LCSSA, IRBuilder, and Hexagon intrinsics, and is restricted to innermost single-block loops with a preheader. Risks/study notes: ownership is manual (`DepChain*` in `SetVector` plus explicit delete), the transform is deliberately narrow, `canReplace` excludes `hi/lo` intrinsics only, and the header’s operand-position rule is relaxed in code for commutative ops.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.h`
Declares the new-pass-manager entry point `HexagonVectorLoopCarriedReusePass` and documents the algorithm in far more detail than the implementation surface. The comments define the intended `DepChain` model, matching criteria, and PHI-based rewrite, so this header is the main study aid for understanding the `.cpp`; risk is documentation drift because the legacy pass and most mechanics live only in the implementation file.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorPrint.cpp`
Defines a `MachineFunctionPass` that injects pseudo vector/predicate dump instructions as `INLINEASM` `.long 0x1dffe0XX` markers for simulator-only tracing, optionally limited by `trace-hex-vector-stores-only`. Important helpers are `isVecReg`, `getInstrVecReg`, `getStringReg`, and `addAsmInstr`; it depends on Hexagon register enums plus machine IR classes and integrates late in codegen as debug instrumentation. Risk: `isVecReg` accepts `WR0..WR15`, but emission only handles `V`, `W`, and `Q`, so a `WR` path would fall into `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/CMakeLists.txt`
Builds the `LLVMHexagonDesc` component from the MC/assembler description sources and links it against `HexagonInfo`, `MC`, and `Support`. Integration is purely build-time, and the main maintenance risk is manual source list synchronization with the actual directory contents and generated-table dependencies (`HexagonCommonTableGen`).

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonAsmBackend.cpp`
Implements the Hexagon `MCAsmBackend`: object-writer creation, fixup-name parsing, fixup metadata, relocation forcing, fixup application, instruction relaxation via extenders, NOP emission with packet parse bits, and final layout padding/reshuffling. Important configuration and symbols are `mno-fixup`, `getFixupKindInfo`’s order-sensitive table, `shouldForceRelocation`, `adjustFixupValue`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, `writeNopData`, and `finishLayout`; it depends on `HexagonFixupKinds`, `HexagonMCInstrInfo`, `HexagonMCChecker`, `HexagonMCShuffler`, and the ELF object writer. Risks/study notes: heavy use of magic bit masks, fatal `llvm_unreachable` paths on invalid fixups/ranges, mutable backend state for relaxation (`RelaxTarget`, `Extender`), and strict coupling to enum order in `HexagonFixupKinds.h`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonBaseInfo.h`
Provides cross-layer Hexagon constants and enums: addressing modes, memory access sizes, register type metadata, machine operand target flags, packet/compound groups, parse bits, instruction class bits, and the packed `TSFlags` layout used by instruction descriptors. Its integration role is foundational across backend and MC code, and the main risk is synchronization with TableGen formats (`HexagonInstrFormat*.td`) because many bit positions and masks are hard-coded here.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonELFObjectWriter.cpp`
Maps Hexagon fixup kinds and `HexagonMCExpr` variants to concrete ELF relocation numbers and marks TLS-relevant symbols as `STT_TLS`. It integrates directly with `HexagonAsmBackend::createObjectTargetWriter`, handles `FK_Data_8` specially as paired 32-bit reloc behavior on this 32-bit target, and otherwise uses a large exhaustive switch. Risk: missing or mismatched fixup/variant handling is a fatal error, so correctness depends on staying aligned with both `HexagonFixupKinds` and `HexagonMCExpr::VariantKind`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonFixupKinds.h`
Defines the authoritative Hexagon target-fixup enum and a few fixup bitmap constants used by encoding/apply-fixup logic. Integration is central for the code emitter, asm backend, and ELF writer; the biggest risk is order coupling, because tables elsewhere explicitly assume this enum order.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.cpp`
Implements textual printing of Hexagon MC instructions, bundles, and duplexes; duplexes print operand 1 then operand 0 separated by vertical tab, and `HasExtender` state controls `#`/`##` prefixes for extended operands and branch targets. Dependencies are `HexagonMCInstrInfo`, generated asm-writer code, and `HexagonBaseInfo` parse-bit constants; risk is that printing is stateful across instructions, so packet-end/extender handling must stay consistent with actual bundle structure.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonInstPrinter.h`
Declares the Hexagon `MCInstPrinter` specialization and documents the bundle/duplex textual format contract. The notable implementation detail exposed here is the private mutable `HasExtender` flag, which explains why printing behavior depends on prior instructions within the same packet.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCAsmInfo.cpp`
Sets Hexagon assembly syntax properties: directives, comment style, alignment, ELF/CFI behavior, inline-asm sentinels, and the `@specifier` names for `HexagonMCExpr` variants. Its integration role is assembler/parser-facing target syntax definition, and the main study point is the `atSpecifiers` table because it must stay aligned with `HexagonMCExpr::VariantKind`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCAsmInfo.h`
Simple declaration of `HexagonMCAsmInfo` with an out-of-line `anchor()` to pin the vtable. There is little logic here; its relevance is mostly type identity and interface exposure for the assembler configuration implemented in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.cpp`
Implements packet legality checking for Hexagon MC bundles by collecting defs/uses/predicate state and running a suite of rule checks covering `.new` consumers, predicate timing, register conflicts, read-only registers, slot pressure, shuffle validity, hardware loops, branch-count restrictions, HVX tmp destinations, reverse vector pairs, and accumulator/tmp interactions. Important symbols include `RelaxNVChecks`, `init`, `registerProducer`, `check*` methods, and the internal sets/maps (`Defs`, `TmpDefs`, `NewPreds`, `LatePreds`, `ReversePairs`); it depends on `HexagonMCInstrInfo`, `HexagonMCShuffler`, register alias iteration, and subtarget feature bits. Risks/study notes: the logic is feature/version-sensitive and dense, some conditions only warn, alias/subregister handling is subtle, and changes in descriptor metadata can silently change validation behavior.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.h`
Declares the bundle-checking API and its tracked state: predicate-conditioned defs, soft defs, tmp defs, late predicates, uses, read-only registers, and reverse vector-pair tracking. This header is useful for understanding checker responsibilities and invariants; it also shows that the checker is reused with different `MCSubtargetInfo`, so behavior is intentionally target-feature dependent.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.cpp`
Encodes Hexagon bundles/duplexes to bytes and chooses relocation fixups for symbolic operands, including `.new` distance encoding and bundle-relative PC addends. Important pieces are the large `ExtFixups`/`StdFixups` tables, `EmitterState`, `parseBits`, `encodeInstruction`, `encodeSingleInstruction`, `getFixupNoBits`, `getExprOpValue`, and `getMachineOpValue`; dependencies include `HexagonMCExpr`, `HexagonFixupKinds`, `HexagonMCInstrInfo`, and generated `HexagonGenMCCodeEmitter.inc`. Risks/study notes: relocation selection is table- and width-driven with many special cases, unsupported combinations are fatal, and emitter correctness depends on maintaining coherent state while walking bundles, duplexes, and extenders.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.h`
Declares the Hexagon `MCCodeEmitter` plus the mutable `EmitterState` used while encoding a bundle. The key study point is API shape: bundle-level emission delegates to per-instruction emission, with expression-to-fixup lowering hidden behind `getExprOpValue`/`getFixupNoBits`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCompound.cpp`
Recognizes specific two-instruction packet patterns and replaces them with compound instructions, mainly compare/testbit plus jump forms and transfer/set plus jump forms. Core symbols are the opcode lookup tables, `getCompoundCandidateGroup`, `getCompoundOp`, `getCompoundInsn`, `lookForCompound`, and `HexagonMCInstrInfo::tryCompound`; it depends on `HexagonMCShuffler` to validate the rewritten packet. Risks: the matcher is narrow and order-sensitive, several immediate paths assume `evaluateAsAbsolute` succeeds, and compounding is rolled back only when reshuffling proves the transformed packet invalid.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCDuplexInfo.cpp`
Implements duplex eligibility and subinstruction derivation for code-size reduction, with explicit grouping rules (`HSIG_*`), iClass computation, slot/extender restrictions, CPU-version quirks, and a large opcode-to-subinstruction mapping. Important symbols are `opcodeData`, `getDuplexCandidateGroup`, `isOrderedDuplexPair`, `deriveSubInst`, `subInstWouldBeExtended`, and `getDuplexPossibilties`; it integrates with bundle formation and the code emitter’s duplex encoding. Risks/study notes: this is rule-heavy and brittle, many cases rely on absolute immediates and hand-written opcode mappings, and even the public helper name contains a typo (`Possibilties`), which suggests mature-but-fragile legacy code.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCELFStreamer.cpp`
Adds Hexagon-specific ELF streaming behavior: bundle-only instruction emission, used-expression visitation, small-data/common symbol placement based on `gpsize`, and emission of target attribute tags from subtarget feature bits. Important symbols are `GPSize`, `emitInstruction`, `HexagonMCEmitCommonSymbol`, `HexagonMCEmitLocalCommonSymbol`, `featureToArchVersion`, and `HexagonTargetStreamer::emitTargetAttributes`; dependencies include `HexagonMCInstrInfo`, ELF sections/symbols, and Hexagon attribute enums. Risks: `emitInstruction` asserts bundle form, common-symbol placement depends on accurate access-size inputs and `GPSize`, and feature-to-attribute mapping must track architecture feature definitions exactly.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCELFStreamer.h`
Declares the Hexagon ELF streamer subclass and its helpers for symbol visitation and common-symbol emission. The integration role is clear from the interface: this layer sits between MC bundle formation and final ELF object emission.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.cpp`
Implements the lightweight `HexagonMCExpr` wrapper around an underlying `MCExpr`, mostly delegating relocation evaluation/printing while carrying Hexagon-specific annotation bits like `MustExtend`, `MustNotExtend`, `S27_2_reloc`, and `SignMismatch`. Integration is indirect but important: assembler/parser/emitter code consults these flags when choosing fixups and extender behavior. Risks: invariants are enforced only by asserts, and semantic meaning lives in consumers rather than in this file itself.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.h`
Defines the target expression type and its `VariantKind` enum for Hexagon relocation/specifier syntax, plus the extension/relocation metadata flags exposed to other MC components. This header is the enum/source of truth that must stay consistent with `HexagonMCAsmInfo`, the code emitter’s relocation tables, and the ELF object writer.
