## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter6/toy.cpp`
- Purpose: full Chapter 6 Kaleidoscope REPL/JIT example. It lexes/parses a small expression language, builds an AST, lowers to LLVM IR, optimizes each function, JITs definitions with ORC, and immediately evaluates top-level expressions.
- Important symbols: `Token` adds control flow and user-defined operator support; AST nodes `IfExprAST`, `ForExprAST`, `PrototypeAST`, `FunctionAST`; parser helpers `ParseIfExpr`, `ParseForExpr`, `ParsePrototype`; codegen globals `TheContext`, `TheModule`, `Builder`, `NamedValues`, `FunctionProtos`, `TheJIT`, and pass manager state.
- Dependencies/config: depends on `../include/KaleidoscopeJIT.h`, ORC JIT, modern pass-manager APIs, and scalar optimization passes (`InstCombine`, `Reassociate`, `GVN`, `SimplifyCFG`). `InitializeModuleAndManagers()` wires module data layout from the JIT and configures instrumentation plus function passes.
- Integration role: acts as the first “control flow + JIT” teaching step. Definitions are added as `ThreadSafeModule`s to the JIT; top-level expressions become `__anon_expr`, are looked up, called as native `double (*)()`, then removed via `ResourceTracker`.
- Risks/study notes: variables are immutable here (`NamedValues` maps directly to `Value*` arguments/loop PHIs), so later chapters must change storage strategy for assignment. `PrototypeAST::codegen()` does no explicit redefinition checking. User-defined binary operators fall through to `assert(F && "binary operator not found!")`, so malformed state aborts instead of reporting a recoverable error.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter7/CMakeLists.txt`
- Purpose: build configuration for Chapter 7’s executable target `Kaleidoscope-Ch7`.
- Important configuration: `LLVM_LINK_COMPONENTS` explicitly lists `Analysis`, `Core`, `ExecutionEngine`, `InstCombine`, `Object`, `OrcJIT`, `Passes`, `RuntimeDyld`, `ScalarOpts`, `Support`, `TransformUtils`, and `native`.
- Dependencies/integration: `TransformUtils` is notable because Chapter 7 uses `Mem2Reg` (`PromotePass`). `OrcJIT` and `RuntimeDyld` support the JIT-based REPL path.
- Role in repo: narrows linkage to the components needed by the Chapter 7 mutable-variable implementation instead of linking all LLVM libraries.
- Study notes: this file shows the chapter’s dependency delta versus Chapter 6 and Chapter 8; it is a quick way to see when mem2reg and mutable-state support enter the tutorial.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter7/toy.cpp`
- Purpose: extends the Chapter 6 REPL/JIT with mutable variables and `var/in` declarations. It switches variable representation from SSA values to stack slots plus optimization-driven promotion.
- Important symbols: new token `tok_var`; new AST `VarExprAST`; `VariableExprAST::getName()` for assignment handling; `CreateEntryBlockAlloca()`; `NamedValues` now maps to `AllocaInst*`; `BinaryExprAST::codegen()` special-cases `'='`; `InitializeModuleAndManagers()` adds `PromotePass()`.
- Dependencies/config: adds `llvm/Transforms/Utils/Mem2Reg.h`; keeps ORC JIT and modern pass managers. `main()` installs `'='` precedence at `2`, enabling assignment expressions in the parser.
- Integration role: demonstrates the standard LLVM frontend pattern for mutable source variables: emit allocas in the entry block, load/store in frontend IR, then rely on mem2reg and scalar passes to recover SSA form.
- Risks/study notes: assignment uses `static_cast<VariableExprAST *>(LHS.get())`; if the LHS is not actually a variable, the null check is not real protection and the pattern relies on frontend discipline. `VarExprAST::codegen()` restores old bindings by writing possibly null allocas back into `NamedValues` instead of erasing them. As in Chapter 6, operator lookup for non-builtin binaries still asserts on missing functions.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter8/CMakeLists.txt`
- Purpose: build configuration for Chapter 8’s ahead-of-time code generation example.
- Important configuration: `LLVM_LINK_COMPONENTS` is simply `all`, then `add_kaleidoscope_chapter(Kaleidoscope-Ch8 toy.cpp)`.
- Dependencies/integration: this broad linkage matches the chapter’s use of target discovery, target machines, asm/codegen initialization, and object-file emission.
- Role in repo: unlike earlier chapter configs, it prioritizes simplicity over a minimal link set because the backend/object emission surface pulls in many LLVM subsystems.
- Study notes: this is the most permissive CMake in the subset; it signals the chapter’s shift from IR/JIT tutorial code to backend tooling.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter8/toy.cpp`
- Purpose: converts the Kaleidoscope frontend into an object-file emitter. It still parses and codegens into LLVM IR, but after the REPL loop it selects the host target and writes `output.o`.
- Important symbols: frontend is largely Chapter 7 style (`tok_var`, `VarExprAST`, allocas, assignment-aware `BinaryExprAST`), but top-level support changes from JIT execution to `InitializeModuleAndPassManager()`, target initialization, `TargetRegistry::lookupTarget`, `TargetMachine::createTargetMachine`, and `legacy::PassManager` emission.
- Dependencies/config: depends on backend headers (`TargetRegistry`, `TargetMachine`, `TargetOptions`, host triple utilities, `raw_fd_ostream`). The module target triple and data layout are set from the selected target machine before object emission.
- Integration role: this is the tutorial bridge from an interpreter/JIT to a compiler backend. It shows how to reuse the same AST/parser/codegen pipeline and swap only the final execution stage.
- Risks/study notes: `main()` never installs `'='` precedence even though assignment codegen exists, so standalone assignment expressions are not parseable here. There is no optimization pipeline beyond whatever the target’s file-emission passes require. The REPL still accepts top-level expressions, but `HandleTopLevelExpression()` only codegens them; nothing executes them.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter9/CMakeLists.txt`
- Purpose: build configuration for Chapter 9’s debug-info example target `Kaleidoscope-Ch9`.
- Important configuration: links `Core`, `ExecutionEngine`, `Object`, `OrcJIT`, `Support`, `TargetParser`, and `native`.
- Dependencies/integration: the source includes many debug-info and analysis headers, but this CMake keeps the link list focused on what the final file uses directly at link time.
- Role in repo: signals that Chapter 9 is still JIT-context code, but the main feature addition is metadata/debug emission rather than new optimization machinery.
- Study notes: compared with Chapter 7, pass-manager-related link components disappear because this chapter prints IR with debug info instead of running an optimizer pipeline.

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter9/toy.cpp`
- Purpose: adds source locations, AST dumping, and DWARF debug metadata generation on top of the mutable-variable frontend. It emits annotated IR rather than executing code.
- Important symbols: `SourceLocation`, `CurLoc`, `LexLoc`, and `advance()` track line/column; `DebugInfo` plus global `KSDbgInfo` manage `DICompileUnit`, cached double type, lexical scopes, and `emitLocation`; `DBuilder` builds metadata; `PrototypeAST` now stores `Line`; AST `dump()` methods expose parse structure.
- Dependencies/config: uses `DIBuilder`, `DILocation`, `DISubprogram`, and module flags for `"Debug Info Version"` plus Darwin-specific `"Dwarf Version"`. `main()` builds a compile unit for synthetic file `fib.ks`, finalizes debug info, and prints the module.
- Integration role: demonstrates how a frontend threads lexical source positions from the lexer into AST nodes, then into LLVM IR debug locations and local variable metadata.
- Risks/study notes: `ForExprAST::dump()` unconditionally dereferences `Step`, and `VarExprAST::dump()` unconditionally dereferences each initializer, so AST dumping can crash for omitted step/initializer cases. `FunctionAST::codegen()` moves `Proto` into `FunctionProtos` but later uses `Proto->getOperatorName()` on the error path; that is a moved-from/null dereference bug. `ParseForExpr()`/`ParseVarExpr()` do not pass explicit source locations into their AST constructors, so loop/var debug locations depend on the parser’s current token at construction time rather than the keyword location.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/genk-timing.py`
- Purpose: generates randomized Kaleidoscope benchmark programs and a shell script that times `toy-mcjit` against `toy-jit`.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` emits `/usr/bin/time` invocations and redirects stdout/stderr per dataset; `KScriptGenerator` emits helper functions, random arithmetic/call-heavy functions, and explicit `printresult(...)` calls; `generateKScript()` drives one dataset.
- Dependencies/config: pure Python script using `random`; hardcodes binaries `./toy-mcjit` and `./toy-jit`, output script `time-toy.sh`, and results file `timing-data.txt`.
- Integration role: creates workload inputs for the MCJIT caching examples. It also tracks call graph reachability (`calledFunctionTable`) and total dynamic call counts for annotation in timing output.
- Risks/study notes: generated call graphs stay acyclic because random calls only target earlier function numbers; that keeps recursive accounting in `updateTotalCallCount()` safe. The timing format string has a typo (`tsytem time`). Files are opened directly with no context managers, which is acceptable for short scripts but not robust tooling.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/split-lib.py`
- Purpose: splits previously generated Kaleidoscope scripts into library-only and call-only halves, then emits helper shell scripts for IR generation and timing.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` benchmarks cached MCJIT twice plus `toy-jit`; `LibScriptGenerator.writeLibGenCall()` emits `./toy-ir-gen < lib > ir`; `splitScript()` routes non-comment `print...` lines to the call file and everything else to the library file.
- Dependencies/config: hardcodes `make-libs.sh`, `time-lib.sh`, `lib-timing.txt`, and a fixed `script_list` of benchmark inputs.
- Integration role: supports the object-cache workflow by precompiling the library portion to IR and reusing it across execution runs.
- Risks/study notes: the split heuristic is textual and only treats lines starting with `print` as calls, so it assumes the generated scripts’ exact shape. Like the timing generator, it depends on specific local binaries and shell paths.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy-jit.cpp`
- Purpose: legacy JIT-oriented Kaleidoscope driver used for timing comparisons against the MCJIT variant. It can optionally preload definitions from an LLVM IR file.
- Important symbols: command-line option `-input-IR`; raw-pointer AST classes and parser; `TheExecutionEngine`, `TheModule`, `TheFPM`; `parseInputIR()` uses `ParseIRFile`; `HandleTopLevelExpression()` obtains native function pointers with `ExecutionEngine::getPointerToFunction`.
- Dependencies/config: uses the older `ExecutionEngine`/legacy pass-manager APIs, `IRReader`, and a classic scalar optimizer pipeline with alias analysis, mem2reg, instruction combining, reassociation, GVN, and CFG simplification.
- Integration role: serves as the non-MCJIT baseline in the cached benchmarking setup. It accepts extra precompiled IR but otherwise JITs directly from the current module.
- Risks/study notes: unlike the chapter code, this version still supports `/` and uses older LLVM APIs (`CreateLoad(V, ...)`, raw `new`, raw `Module*`). Under `#ifdef USE_MCJIT`, `UnaryExprAST::Codegen()` references symbols not declared in this file (`TheHelper`, `MakeLegalFunctionName`), so that build mode would be fragile unless additional compile-time wiring exists elsewhere. AST ownership is manual and leaks by design in this sample.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/cached/toy.cpp`
- Purpose: MCJIT-based Kaleidoscope driver with module-level caching support and optional IR preloading. It is the main executable under test in the cached benchmark flow.
- Important symbols: command-line flags `-input-IR` and `-use-object-cache`; helper utilities `GenerateUniqueName()` and `MakeLegalFunctionName()`; `MCJITObjectCache` persists compiled objects for IR-tagged modules; `MCJITHelper` manages many modules, execution engines, cross-module symbol lookup, and lazy compilation; `HelpingMemoryManager` extends symbol resolution across engines.
- Dependencies/config: uses `MCJIT`, `ObjectCache`, `SectionMemoryManager`, `IRReader`, filesystem/path utilities, and legacy scalar optimization passes. IR-loaded modules are tagged with module IDs prefixed by `IR:` so cache logic can recognize them.
- Integration role: this is the “cached MCJIT” experiment harness. New definitions go into helper-managed modules, cross-module calls are resolved through `MCJITHelper`, and IR-backed libraries can reuse cached object files across runs.
- Risks/study notes: visible compile-time issue at the end of `main()` calls `TheHelper->print(errs())`, but the helper class defines `dump()` rather than `print()`. `PrototypeAST::Codegen()` creates functions under mangled `FnName` but, on conflict, looks up `M->getFunction(Name)` instead of `FnName`; that mismatch is risky for illegal/operator names. As in other mutable-variable examples, assignment uses unchecked `static_cast` to `VariableExprAST*`.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/genk-timing.py`
- Purpose: same benchmark-input generator pattern as the cached script, but targets the “complete” toy binary that switches between JIT and MCJIT through flags.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` emits three runs per dataset: original MCJIT, lazy MCJIT, and classic JIT; `KScriptGenerator` is the same randomized Kaleidoscope workload generator with call-graph accounting.
- Dependencies/config: hardcodes `./toy` with options `-suppress-prompts`, `-use-mcjit=true|false`, and `-enable-lazy-compilation=true|false`; writes `time-toy.sh` and `timing-data.txt`.
- Integration role: provides comparable workloads for evaluating lazy compilation effects in the more feature-complete executable.
- Risks/study notes: the script structure intentionally mirrors the cached version, so differences mainly reflect command-line API changes in the target binary. As above, `updateTotalCallCount()` assumes an acyclic call graph, which the generator maintains by only calling earlier functions.

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/split-lib.py`
- Purpose: splits generated `.k` programs into reusable library and call files for the “complete” MCJIT/JIT benchmarking workflow.
- Important symbols: `TimingScriptGenerator.writeTimingCall()` benchmarks cached lazy MCJIT twice and classic JIT once using the unified `./toy` binary; `LibScriptGenerator.writeLibGenCall()` uses `-dump-modules` to turn library input into IR.
- Dependencies/config: hardcoded options include `-suppress-prompts`, `-use-mcjit`, `-enable-lazy-compilation`, `-use-object-cache`, and `-input-IR`; output helpers are `make-libs.sh`, `time-lib.sh`, and `lib-timing.txt`.
- Integration role: prepares the two-phase benchmark where library code is compiled once to IR/object-cache-friendly form and the call driver is run repeatedly against it.
- Risks/study notes: like the cached splitter, the partition logic is purely line-prefix based and assumes generated scripts put every executable driver line under `print...`. It is workflow glue, not a general Kaleidoscope parser.
