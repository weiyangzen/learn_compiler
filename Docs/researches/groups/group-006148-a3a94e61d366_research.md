## `sources/llvm-project/llvm/include/llvm-c/Core.h`
- Purpose: primary C ABI for LLVM IR construction, inspection, mutation, serialization, memory buffers, pass managers, and threading; it is the bridge for non-C++ consumers of `libLLVMCore` and adjacent IR-facing facilities.
- Important symbols/configuration: large stable enum surface (`LLVMOpcode`, `LLVMTypeKind`, `LLVMLinkage`, `LLVMCallConv`, `LLVMValueKind`, predicates, atomic orderings/RMW ops, fast-math flags, GEP no-wrap flags, `LLVMTailCallKind`); opaque refs come from `llvm-c/Types.h`; `LLVM_FOR_EACH_VALUE_SUBCLASS` drives the `LLVMIsA*` RTTI-style cast API.
- API shape: organized by IR ownership layers and lifetimes: contexts, modules, types, values, metadata, operand bundles, basic blocks, instructions, builders, memory buffers, pass managers. Many creation APIs have explicit dispose pairs (`LLVMContextDispose`, `LLVMDisposeModule`, `LLVMDisposeBuilder`, `LLVMDisposeMessage`, etc.).
- Dependencies: `Deprecated.h`, `ErrorHandling.h`, `ExternC.h`, `Visibility.h`, `Types.h`; exported functions use `LLVM_C_ABI`/`LLVM_C_EXTERN_C_BEGIN` for ABI visibility and C linkage.
- Integration role: this is the canonical header bindings target when embedding LLVM IR generation or analysis in C, Rust, Zig, Go, etc.; it exposes both high-level building APIs (`LLVMBuild*`) and low-level inspection/edit APIs (`LLVMGetOperand`, metadata access, instruction mutation).
- Risks: many APIs are type-sensitive but accept generic `LLVMValueRef`, so misuse is easy and usually detected only dynamically; several families are transitional or deprecated (`*InContext` replacing global-context APIs, `*2` replacing size-truncated variants, old debug intrinsic model vs “new debug info format” DbgRecords); enum numeric stability matters for FFI consumers, especially `LLVMOpcode`.
- Study notes: read it in layers rather than linearly: context/module ownership first, then type system, then value hierarchy, then builder/instruction APIs. Pay attention to modern replacements like `LLVMBuildLoad2`, `LLVMArrayType2`, `LLVMGetValueName2`, opaque pointer helpers, and DbgRecord APIs because they signal current IR model direction.

## `sources/llvm-project/llvm/include/llvm-c/DataTypes.h`
- Purpose: portability shim for fixed-width integer and related host types used by the LLVM C API.
- Important symbols/configuration: relies on `<inttypes.h>`/`<stdint.h>`; defines/normalizes `INT64_MAX`, `INT64_MIN`, `UINT64_MAX`; on MSVC it provides `ssize_t`.
- Dependency behavior: non-MSVC builds require C++ consumers to have `__STDC_LIMIT_MACROS` and `__STDC_CONSTANT_MACROS` visible before inclusion if the standard library does not expose `UINT32_MAX`/`UINT32_C` by default.
- Integration role: foundational compatibility header used by other public C headers such as the disassembler types.
- Risks: portability assumptions are explicit and compile-breaking by design; AIX gets special `INT64_*` handling; MSVC gets a custom `ssize_t`, so downstream code must avoid conflicting definitions.
- Study notes: this file is small but important for ABI cleanliness across toolchains; it is mostly about avoiding host-header inconsistencies, not defining LLVM-specific semantics.

## `sources/llvm-project/llvm/include/llvm-c/DebugInfo.h`
- Purpose: experimental C API for constructing, querying, and attaching DWARF-oriented debug metadata and debug records.
- Important symbols/configuration: `LLVMDIFlags`, `LLVMDWARFSourceLanguage`, `LLVMDWARFEmissionKind`, `LLVMMetadataKind`, `LLVMChecksumKind`, `LLVMDWARFMacinfoRecordType`; `LLVMDebugMetadataVersion()` and module-level debug metadata version querying expose format versioning.
- API shape: centered on `LLVMDIBuilderRef` lifecycle (`LLVMCreateDIBuilder*`, `LLVMDIBuilderFinalize`, `LLVMDisposeDIBuilder`) plus factories for compile units, files, scopes, subprograms, types, variables, expressions, macros, labels, and debug locations.
- Integration role: sits on top of `Core.h` metadata/value APIs to let frontends emit debuggable IR, including both classic metadata attachment and the newer non-instruction debug-record path (`LLVMDIBuilderInsert*Record*`, `LLVMDbgRecordRef` interop from `Core.h`).
- Dependencies: includes `ExternC.h`, `Types.h`, `Visibility.h`; semantically depends on `LLVMModuleRef`, `LLVMValueRef`, `LLVMMetadataRef`, `LLVMBasicBlockRef`, and the new debug-info mode surfaced in `Core.h`.
- Risks: header explicitly says the interface is experimental and not stable; there is an active migration around “new debug format” vs legacy debug intrinsics; many builders require correct finalize ordering and metadata graph management, including temporary nodes and RAUW flows.
- Study notes: separate the API into three tracks when learning it: metadata graph construction, source-location attachment, and variable-location emission. The “new debug format” record insertion APIs are the most change-sensitive area and are only valid when `LLVMIsNewDbgInfoFormat()` is enabled.

## `sources/llvm-project/llvm/include/llvm-c/Deprecated.h`
- Purpose: defines the C-compatible deprecation annotation macro used across the LLVM C API.
- Important symbols/configuration: `LLVM_ATTRIBUTE_C_DEPRECATED(decl, message)` selects between Clang message-bearing attributes, GCC deprecated attributes, MSVC `__declspec(deprecated(message))`, or a no-op fallback.
- Dependencies: relies on compiler feature detection via `__has_feature`; deliberately avoids C++-only machinery.
- Integration role: centralizes public deprecation markings so headers like `Core.h` can phase out global-context APIs and old size-limited entry points without changing call syntax.
- Risks: deprecation-message quality depends on compiler support; GCC path drops the custom message; unsupported compilers silently lose deprecation diagnostics.
- Study notes: useful as a map for API evolution because every deprecated public symbol in these headers expands through this macro.

## `sources/llvm-project/llvm/include/llvm-c/Disassembler.h`
- Purpose: public C interface for target disassembly, including symbolic disassembly hooks.
- Important symbols/configuration: disassembler creation overloads progress from triple-only to triple+CPU to triple+CPU+feature string (`LLVMCreateDisasm*`); `LLVMSetDisasmOptions` supports formatting options like markup, immediate hex printing, alternate printer variant, comments, latency, and color.
- Core runtime API: `LLVMDisasmInstruction` takes raw bytes, PC, and an output buffer, returning decoded instruction size or zero on failure; `LLVMDisasmDispose` tears down the context.
- Dependencies: includes `DisassemblerTypes.h`, `ExternC.h`, `Visibility.h`; symbolic decoding behavior depends on the callback types and reference conventions defined in `DisassemblerTypes.h`.
- Integration role: front door for embedding LLVM MC disassembly in tooling such as objdump-like utilities, profilers, debuggers, or binary analysis wrappers.
- Risks: success depends on target triple/CPU/feature correctness; output is buffer-based and caller-managed; symbolic disassembly is callback-driven and target-specific, so consumers must match the expected `TagType` contract.
- Study notes: conceptually this header is thin; most semantics live in the callback protocol and option bits rather than in complex object models.

## `sources/llvm-project/llvm/include/llvm-c/DisassemblerTypes.h`
- Purpose: shared type and callback definitions for the disassembler C API, especially symbolic operand/reference handling.
- Important symbols/configuration: opaque `LLVMDisasmContextRef`; callback typedefs `LLVMOpInfoCallback` and `LLVMSymbolLookupCallback`; relocation-expression carrier structs `LLVMOpInfoSymbol1` and `LLVMOpInfo1`.
- Target/protocol constants: defines variant-kind constants for generic, ARM, and ARM64 symbolic formatting, plus input/output reference-type constants for branches, PC-relative loads, ARM64 instruction forms, stubs, literal-pool references, ObjC references, and demangled C++ names.
- Dependencies: includes `llvm-c/DataTypes.h` and `<stddef.h>`/`<cstddef>` for portable integer and size types.
- Integration role: this is the ABI contract between LLVM’s disassembler and host tooling that wants richer symbolic annotations than plain mnemonic decoding.
- Risks: comments make clear that callback payload meaning is target- and `TagType`-specific; wrong interpretation of `VariantKind`, `ReferenceType`, or `TagBuf` layout will produce subtly incorrect symbolic output.
- Study notes: the most important concept is the split between operand-level symbolic recovery (`LLVMOpInfoCallback`) and broader address-to-symbol lookup (`LLVMSymbolLookupCallback`); `LLVMOpInfo1` models the common `AddSymbol - SubtractSymbol + Offset` relocation form.
