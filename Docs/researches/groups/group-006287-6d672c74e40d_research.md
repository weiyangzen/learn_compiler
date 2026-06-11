## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/CMakeLists.txt`
Build definition for the `LLVMMIRParser` component library. It compiles `MILexer.cpp`, `MIParser.cpp`, and `MIRParser.cpp`, exports headers from `llvm/CodeGen/MIRParser`, depends on generated intrinsics (`intrinsics_gen`), and links against parser/codegen/core/MC/target support libraries.

Integration-wise this is the narrow build boundary for MIR parsing: lexer, instruction parser, and top-level MIR/YAML parser live together, while consumers rely on linked LLVM subsystems such as `AsmParser`, `CodeGen`, `MC`, and `Target`. Risk is mostly dependency churn: changes in target serialization, IR parsing, or MC metadata APIs can break this library even when MIRParser-local code is unchanged.

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.cpp`
Implements tokenization for MIR machine-instruction text. Core pieces are the internal `Cursor` helper, `MIToken` mutators, and `lexMIToken`, which applies a fixed recognition order over comments/whitespace, block labels, registers, IR references, literals, metadata, punctuation, escaped IR values, and quoted strings.

Important symbols/configuration:
- `skipWhitespace`, `skipComment`, `skipMachineOperandComment` handle MIR-specific trivia.
- `getIdentifierKind` and `getMetadataKeywordKind` hardcode MIR keyword vocabularies, including register flags, CFI ops, memory flags, debug markers, and metadata forms.
- `maybeLex*` helpers encode concrete MIR spellings like `%bb.`, `%stack.`, `%ir.`, `%subreg.`, `@global`, `&extern`, `<mcsymbol ...>`, backtick-quoted IR constants, and hex/float literal forms.
- `unescapeQuotedString` supports `\\` and hex-byte escapes inside quoted strings.

Dependencies are LLVM ADT utilities (`StringRef`, `StringSwitch`, `APSInt`, hex helpers) plus the `MIToken` API from `MILexer.h`. Integration role is strict: parser behavior downstream depends on this token classification and ordering, especially cases where syntax overlaps (`%` registers vs `%bb.`/`%ir.`, identifiers vs keywords, hex integer vs float-like encodings).

Risks/study notes:
- `skipMachineOperandComment` has no EOF guard; an unterminated `/* ...` comment can advance until it finds `*/`, so malformed input handling here is less defensive than most other lexers in the file.
- Keyword tables are duplicated policy: adding new MIR syntax requires updating lexer mappings first or the parser will only see generic identifiers/errors.
- `lexMIToken` recognition order matters; changing it can silently reinterpret valid MIR.

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MILexer.h`
Declares the MIR token model and the `lexMIToken` entry point. `MIToken::TokenKind` is the shared ABI between lexer and parser, covering punctuation, MIR keywords, metadata keywords, register/global/block reference forms, literals, and special operand encodings.

Important API surface:
- `MIToken` stores `Kind`, source `Range`, optional `StringValue`, owned string storage for unescaped text, and `APSInt` integer payloads.
- Convenience predicates (`isRegister`, `isRegisterFlag`, `isMemoryOperandFlag`, `isNewlineOrEOF`, `hasIntegerValue`) encode parser-facing token classes.
- `lexMIToken(StringRef, MIToken&, function_ref<...>)` consumes one token and returns the remaining source slice.

Dependencies are intentionally light: `APSInt`, `StringRef`, `Twine`, and `function_ref` conventions from LLVM. Integration role is foundational: `MIParser.cpp` relies on these token categories instead of re-decoding syntax.

Risks/study notes:
- Token kinds are extensive and tightly coupled to parser switches; adding/removing enum members requires coordinated updates in lexer, parser, and likely printer/tests.
- `hasIntegerValue()` defines which token kinds participate in generic integer extraction; forgetting a new numeric token there would create subtle parse failures rather than type errors.

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIParser.cpp`
This is the main parser for machine-instruction text inside MIR bodies and for standalone operand/reference snippets. It also owns target/function-local parsing state caches (`PerTargetMIParsingState`, `PerFunctionMIParsingState`) used to resolve registers, opcodes, reg masks, subregister indices, target flags, IR slots, basic blocks, stack objects, metadata, and virtual register declarations.

Important symbols/configuration:
- `PerTargetMIParsingState` lazily builds name-to-object maps from `TargetInstrInfo`, `TargetRegisterInfo`, and `RegisterBankInfo`; `setTarget` invalidates them on subtarget changes.
- `PerFunctionMIParsingState` tracks per-function slots: virtual registers, MBB ids, stack objects, constant pool entries, jump tables, machine metadata nodes, and IR slot maps.
- `MIParser` exposes both full-body parsing (`parseBasicBlockDefinitions`, `parseBasicBlocks`, `parse`) and many standalone parsers (`parseRegisterReference`, `parseMDNode`, `parsePrefetchTarget`, etc.).
- Operand parsing is broad: registers with flags/types/ties, immediates, IR constants, LLT types, MBBs, frame indices, globals, symbols, metadata, CFI instructions, predicates, shuffle masks, target indices, inline asm symbolic operands, lane masks, reg masks, and memory operands with AA/atomic metadata.
- Machine-instruction decoration parsing includes pre/post symbols, heap alloc markers, `pcsections`, `mmra`, `cfi-type`, deactivation symbols, debug instruction numbers, debug locations, and `::` memory operands.

Dependencies are extensive: LLVM IR parser/slot mapping, CodeGen machine IR classes, MC CFI/DWARF support, target interfaces, and MIR formatter hooks. Integration role is central: this is the concrete bridge from textual MIR syntax into populated `MachineInstr`, `MachineMemOperand`, `MachineBasicBlock`, and metadata structures.

Risks/study notes:
- Parser correctness depends heavily on lexer tokenization and on target-provided serializers/deserializers (`getSerializable*`, `getMIRFormatter`, custom PSV parsing).
- There are multiple two-phase workflows: block definitions are parsed before instructions; machine metadata allows forward references; virtual registers may be declared in YAML then refined in operands.
- Some validation is intentionally partial and deferred to verifier (`MF.verify`, machine verifier); the parser often constructs objects first and checks semantic consistency later.
- There are visible typo/maintenance signals (`AddFalthroughFrom`, several FIXME/TODOs) that mark areas where behavior is legacy or intentionally incomplete, especially around bundles, duplicate attributes, custom symbols, and target-specific extensions.

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIRParser.cpp`
Top-level MIR file parser that combines optional embedded LLVM IR parsing with YAML machine-function deserialization and machine-function initialization. `MIRParserImpl` owns the `SourceMgr`, YAML input stream, shared IR slot mapping, optional reusable per-target parse state, and diagnostic translation between YAML/block-scalar locations and MI-string-relative diagnostics.

Important symbols/configuration:
- `parseIRModule` handles the first YAML document specially: either block-scalar LLVM IR via `parseAssembly`, or dummy/no-IR mode.
- `parseMachineFunctions` iterates remaining YAML documents and dispatches `parseMachineFunction`.
- `initializeMachineFunction` is the orchestration point: set machine-function flags/properties, parse register info, constants, machine metadata, MBB definitions, frame info, jump tables, instructions, target-specific `MachineFuncInfo`, reserved regs, computed properties, call-site info, called globals, prefetch targets, debug-value tracking, and final verifier.
- Helper initializers cover stack/frame objects, jump tables, callee-saved info, debug attachments, machine metadata forward refs, and source-range-aware parsing of MBB/register/metadata snippets embedded in YAML fields.
- `computeFunctionProperties` recomputes structural properties (`NoPHIs`, `IsSSA`, `NoVRegs`, fake uses, tied-op rewrite status) and checks conflicts against YAML-declared properties.

Dependencies span YAML traits/mappings, LLVM IR parsing, `MachineModuleInfo`, `MachineFunctionAnalysis`, target machine hooks, and the lower-level MI parser. Integration role is the ingestion layer for `.mir` files: it reconstructs `Module` and `MachineFunction` state from serialized YAML plus instruction text.

Risks/study notes:
- Initialization order is critical: MBBs must exist before frame/jump-table/instruction parsing; target state is reused across functions but reset when subtarget changes.
- Diagnostics are carefully remapped from embedded block scalars and inline MI strings; bugs here can make MIR authoring/debugging much harder even when parsing logic is correct.
- `initializePrefetchTargets` is invoked twice in `initializeMachineFunction`; that is visible in this file and worth checking when studying behavior changes.
- Dummy-function mode (`NoLLVMIR`) is intentionally lossy: it enables MIR-only files, but only with synthesized trivial IR functions.

## `sources/llvm-project/llvm/lib/CodeGen/MIRPrinter.cpp`
Implements MIR serialization for modules and machine functions. It converts `MachineFunction` state into YAML plus textual machine-basic-block bodies, mirroring the parser’s expectations. The file also provides `guessSuccessors` and `MIRFormatter::printIRValue`, which are shared formatting utilities for MIR text.

Important symbols/configuration:
- Hidden CL options: `simplify-mir` omits default/unnecessary detail; `mir-debug-loc` controls debug-location printing.
- `MFPrintState` carries `MachineModuleSlotTracker`, register-mask ids, frame-index-to-printable-operand mapping, and sync-scope names.
- Conversion helpers populate YAML sections: MRI/liveins/CSR info, frame info, stack objects, entry-value debug objects, call-site info, constant pool, jump tables, machine metadata nodes, called globals, and prefetch targets.
- `printMBB`, `printMI`, and `printMIOperand` emit the textual MIR body, including instruction flags, operands, bundles, optional symbols/metadata, and `::` memory operands.
- `printStackObjectReference` and `FrameIndexOperand` preserve human-readable `%stack.N.name` / `%fixed-stack.N` spellings consistent with parser expectations.

Dependencies are the machine IR model, YAML mapping layer, slot trackers, target register/instruction info, MIR formatter hooks, and LLVM support/printing utilities. Integration role is the serialization counterpart to `MIRParser.cpp` and `MIParser.cpp`; round-trip fidelity depends on this file matching parser syntax exactly.

Risks/study notes:
- Printer/parser coupling is tight: any new opcode flag, operand kind, metadata spelling, or YAML field must usually be added on both sides.
- `SimplifyMIR` deliberately changes output detail; tests relying on exact MIR structure need to account for that mode.
- Successor printing is heuristic: `guessSuccessors`/`canPredictSuccessors` suppress explicit successor lists when derivable, so control-flow serialization is partly canonicalized rather than purely structural.
- Comments note external tooling coupling too: MI flag spellings must stay synchronized with `llvm/utils/update_mir_test_checks.py`.
