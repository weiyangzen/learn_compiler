## `sources/llvm-project/clang/lib/CodeGen/CGDebugInfo.cpp`

This chunk implements several debug-info helpers in Clang CodeGen: call-site debug metadata gating, constant-value debug expressions, lexical scope debug lifetime management, and UBSan-related synthetic debug locations.

Important symbols:

- `CGDebugInfo::getCallSiteRelatedAttrs()` returns `llvm::DINode::FlagAllCallsDescribed` only when optimized code, real debug info, `DebugCallSiteInfo`, and DWARF support are present. DWARF v5 is accepted directly; DWARF v4 is accepted only for LLDB/GDB tuning.
- `CGDebugInfo::createConstantValueExpression()` emits `DIExpression` constant values for integer or floating `APValue`s that fit in 64 bits. Wider constants and unsupported value kinds return `nullptr`.
- `CodeGenFunction::LexicalScope` starts and ends lexical block debug ranges using `EmitLexicalBlockStart/End`, while also managing cleanup forcing at scope exit.
- `SanitizerHandlerToCheckLabel()` and `SanitizerOrdinalToCheckLabel()` map sanitizer checks/kinds to synthetic `__ubsan_check_*` labels.
- `CodeGenFunction::SanitizerAnnotateDebugInfo()` optionally wraps the current debug location in a synthetic inline-at location for sanitizer checks configured by `SanitizeAnnotateDebugInfo`.
- `SanitizerDebugLocation` is an RAII helper that applies the sanitizer debug location and tracks `IsSanitizerScope`.

Dependencies and configuration:

- Relies heavily on `CGM.getCodeGenOpts()` for optimization level, DWARF version, debugger tuning, call-site debug emission, and sanitizer annotation policy.
- Uses LLVM debug metadata APIs: `llvm::DILocation`, `llvm::DINode::DIFlags`, `llvm::DIExpression`, and `llvm::DIFile`.
- Uses Clang semantic value types such as `clang::ValueDecl`, `APValue`, `APSInt`, and sanitizer definitions from `Sanitizers.def`.
- Sanitizer label generation depends on macro tables: `LIST_SANITIZER_CHECKS` and `SANITIZER(...)`.

Integration role:

- Bridges Clang frontend/codegen state into LLVM debug metadata.
- Ensures debug metadata is sensitive to target/debugger capabilities rather than emitted unconditionally.
- Provides RAII-based scope hooks so lexical debug blocks align with CodeGen cleanup scopes.
- Gives sanitizer-generated code distinguishable synthetic inline frames, allowing downstream tools to attribute sanitizer checks consistently.

Risks and edge cases:

- Constant debug expressions are limited to values representable in 64 bits; wider integer constants silently lose debug-value expression emission via `nullptr`.
- `SanitizerOrdinalToCheckLabel()` replaces every non-alpha character with `_`, including underscores already introduced by the prefix if processed; this is intentional per comment but worth noticing when comparing generated labels.
- The sanitizer synthetic file is hardcoded as `sanitizer/ubsan_interface.h`, used for attribution consistency rather than source fidelity.
- `SanitizerDebugLocation` asserts that sanitizer scopes are not nested; nested use would fail in assertions builds.
- DWARF v4 call-site attributes are emitted only for LLDB/GDB tuning, reflecting debugger compatibility assumptions.

Study notes:

- This code is a good example of Clang’s conservative debug-info emission: metadata is produced only when optimization/debug settings and consumer support make it useful.
- RAII objects here affect both emitted debug scopes and CodeGen cleanup behavior, so destructor ordering matters.
- Sanitizer debug annotation does not change the original source location directly; it creates a synthetic inline-at chain around the current location when configured.
