## `sources/llvm-project/clang/test/ClangScanDeps/modules-implementation-module-map.c`
Lit regression for `clang-scan-deps` when a TU is compiled as implementation of a private framework module via `-fmodule-name=FWPrivate`. The key configuration is the split framework with `module.modulemap` and `module.private.modulemap`; the check ensures the scan emits the private module map in `-fmodule-map-file`, records the TU/private modulemap as `file-deps`, and does not get confused by the warning-triggering private module name.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-implied-args.c`
Verifies round-trippable command canonicalization for module scans, specifically that `-ffast-math` stays explicit while its implied low-level options (`-menable-no-infs`, `-menable-no-nans`, `-mreassociate`) are not re-emitted after module option normalization. Dependencies are minimal (`module.modulemap`, `mod.h`, `tu.c`); study this for how scan output distinguishes user args from driver-implied args.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-in-stable-dirs.c`
Exercises `is-in-stable-directories` propagation for modules found entirely under a sysroot-like tree, including a second compile that introduces `-ivfsoverlay` and a local fallback header outside the SDK. Important symbols/configuration are modules `A/B/C/D/NotInSDK`, `USE_VFS`, sysroot search flags, and the overlay JSON; risk-wise, the test proves only `A` remains “stable” and guards against over-marking transitive/localized modules.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-incomplete-umbrella.c`
Two-part regression for incomplete framework umbrellas: first, a TU textually includes `FW/Two.h`; second, a regular module `Mod` includes the same framework headers. The scan must report both explicitly imported module `FW` and non-imported-but-loaded private module `FW_Private`, keep their `link-libraries`/`file-deps`, and generate rsp-compatible outputs; this is a good study case for module discovery beyond direct `@import`.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-minimize-extension.c`
Checks that dependency-directive minimization still runs on atypical source/header extensions like `header.pch`. The critical dependency is `header.pch` including `b.h` and referencing `B`; if minimization skipped the `.pch` file, scan/build would fail semantically, so this guards extension-sensitive scanner paths.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-minimize-module.c`
Minimal regression ensuring module source headers are themselves minimized/scanned before lexing full contents. `a.h` contains `#error blah`; the test’s value is that scanning should stop at dependency-directive handling rather than tripping the `#error`, so it isolates the preprocessing-minimizer path used for module inputs.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-mmap-redef.c`
Negative test for duplicate module definitions inside one `module.modulemap`. The only real symbol is module `A`; the scan is invoked with `-module-names=A` and must surface a precise redefinition diagnostic with original-location note, making this a parser/error-reporting regression rather than a dependency-shape test.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-no-undeclared-includes.c`
Validates interaction between module scanning and `[no_undeclared_includes]`: `user.h` uses `__has_include("undeclared.h")`, but the scanner/compiler should pretend undeclared module headers are unavailable. The scan still tracks `undeclared/module.modulemap` as a file dependency via search configuration, yet only builds module `User`; this is important for include-visibility semantics and avoiding false textual reachability.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-stale.c`
Incremental-build regression around a PCH and TU sharing a common module input. `mod_common.h` is first built with `MOD_COMMON_MACRO=0`, then rewritten to `1`, and the second TU scan must invalidate stale module state and discover new dependency `mod_tu_extra`; key integration role is ensuring PCH-derived module state does not mask TU-side rebuild needs.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-submodule.c`
Checks that when a PCH depends on a precompiled submodule, the scan records the dependency on the top-level module (`ModCommon`) rather than a submodule lacking full metadata like modulemap path. The test copies an input fixture tree, scans/builds PCH then TU, and is mainly about dependency identity normalization across PCH/module boundaries.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-via-submodule.c`
Similar PCH regression, but here the common prebuilt dependency is discovered through a submodule import path instead of top-level inclusion. The expected behavior is still stable top-level dependency tracking (`ModCommon` for PCH, `ModTU` for TU), so this file is useful for studying discovery through submodule export graphs.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-dangling.c`
Stress test for scanning a TU whose PCH exposes many explicitly built modules; the historical bug was a dangling iterator when 16+ retrieved modules were processed. Symbols are synthetic modules `mod_00` through `mod_16` plus umbrella `mod`; there is little semantic complexity, but it is ABI/tooling-relevant because it covers scanner state lifetime under large module sets.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-imports.c`
Regression ensuring a module compiled with `-fmodule-name=C` does not inherit unrelated modular deps (`A`, `B`) from an included PCH. The key graph is `prefix.h -> B -> A`, TU textual `C.h`, and `D.h` importing `C`; scan output for module `C` must depend only on `E`, showing correct partitioning between PCH imports and active module build context.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-signature-mismatch.c`
Negative test for stale PCH module signatures when `-Xclang -fmodules-hash-content` is in use. It scans/builds module `A` and a PCH, swaps `a.h` for same-length `a_alt.h`, rebuilds `A`, then scans a TU using the old PCH; the required diagnostic sequence proves `clang-scan-deps` validates precompiled-file signatures during scanning, not only later compilation.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch.c`
Comprehensive PCH integration test: scan/build PCH-side modules (`ModCommon1`, `ModCommon2`, `ModPCH`), then scan/build a TU and a TU that shares common modules with the PCH. Important checks are that dependency scanning itself does not create the PCH file, TU scans depend on `pch.h.pch`, and common modules may be referenced by explicit `-fmodule-file` without being redundantly rebuilt.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-relocated-mm-macro.c`
Crash regression for conflicting PCM reloads after a framework is copied into an earlier `-F` search location. `tu1.m` first builds `B` against `A` from `frameworks2`; after copying `A.framework` into `frameworks1`, `tu2.m` forces `B` rebuild and then tests macro lexing with `MACRO_A`; risk area is lexer state honoring “cut off lexing” when newer PCM supersedes older one.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module-incremental.c`
Incremental symlink canonicalization test: first scan builds `Mod` through canonical `include/module`, second scan reaches it only via `include/symlink-to-module`. The stable requirement is one PCM with canonical modulemap path and identical explicit-module rsp output across scans, showing hash/modulemap resolution is symlink-insensitive when the dependency is discovered transitively.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module.c`
Non-incremental counterpart ensuring a module’s chosen modulemap path is determined by its own dependency graph, not by unrelated symlinked imports elsewhere. `Foo` should reference `include/module/module.modulemap` even though `other.h` also includes `symlink-to-module/mod.h`; the risk being guarded is path pollution from external graph branches.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-vfs.c`
Checks that framework directories participating in VFS remapping are not over-canonicalized away from the overlay root. The overlay remaps headers under `frameworks-symlink/FW.framework/Headers` to copied files, and the scan/build must keep the symlinked framework modulemap path while using overlay-resolved `copy/FW.h` and `copy/Header.h` as `file-deps`.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir.c`
Symlink/canonicalization regression covering both normal modules and versioned frameworks. The key requirement is canonicalizing the module map file path (`module/module.modulemap`, `module/F.framework/...`) without rewriting the module directory in a way that breaks header lookup; multiple TUs and `-F` variants ensure the same module identity is reused.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink.c`
PCH/module scan regression where a module header is reached through a symlink (`symlink.h -> original.h`) and later the TU includes the original directly. The meaningful dependencies are the PCH build of module `mod` plus TU macro usage from `original.h`; the test is aimed at path consistency during validation/minimization with symlinked headers.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-transitive.c`
Verifies that transitive module dependencies are recorded, but only immediate modulemap references needed for the module build are passed on the command line. `first` depends on `second`, which depends on `third`; the check specifically forbids `-fmodule-map-file` for `third` in `first`’s command line while still tracking `second` as a module dep.

## `sources/llvm-project/clang/test/ClangScanDeps/modules.cpp`
Classic multi-TU dependency scan test for modules in make-style output, run against both normal clang and clang-cl compilation databases and multiple thread counts/modes. It validates deterministic-enough dependency contents (`module.modulemap`, `header.h`, `header2.h`, optional Darwin `SDKSettings.json`) despite non-deterministic TU order.

## `sources/llvm-project/clang/test/ClangScanDeps/more-content-after-headerguard.c`
Regression for the preprocessor’s header-guard optimization in the scanner: `top.h` has tokens after the closing `#endif`, so a second include must not be suppressed. Dependencies `n1.h`, `n2.h`, and conditional `n3.h` prove the scanner respects “extra content after guard” and reprocesses the header.

## `sources/llvm-project/clang/test/ClangScanDeps/multiple-commands.c`
Exercises JSON output for a single compile command that expands into multiple driver jobs, such as `-no-integrated-cpp` and `-save-temps=obj`. Key configuration is `x86_64-apple-darwin`, explicit `commands` arrays, and rsp replay for module plus each TU phase; this file is central for tooling that consumes per-job rather than per-TU dependency commands.

## `sources/llvm-project/clang/test/ClangScanDeps/no-werror.cpp`
Simple regression ensuring dependency scanning is not derailed by warnings that would otherwise escalate; it reuses a system header fixture and checks both clang and clang-cl flavored inputs. The visible source only supplies `MACRO 201411L` and includes `sys-header.h`, so the integration focus is command adjustment, not language semantics.

## `sources/llvm-project/clang/test/ClangScanDeps/p1689-mf-nested-dir.c`
Checks `-format=p1689` behavior when the compiler command requests `-MF` output in a not-yet-existing nested directory. The primary symbol is the single TU `hello.c`; the scanner must create `obj/nested/hello.o.d` and emit valid P1689 JSON referencing `primary-output`, which matters for build-system interoperability.

## `sources/llvm-project/clang/test/ClangScanDeps/prebuilt-modules-in-stable-dirs.c`
Regression for `is-in-stable-directories` in the presence of prebuilt modules and PCH reuse. `A` is fully SDK-resident, while `B/B_transitive/C/D` can pull in overlaid local content through `B_vfs.h`; the test ensures only modules whose full closure stays stable are marked as such during both PCH and client scans.

## `sources/llvm-project/clang/test/ClangScanDeps/preprocess_minimized_pragmas.cpp`
Checks preprocessing minimization with pragma-based include aliasing, both with and without Microsoft extensions. The visible file just includes `preprocess_minimized_pragmas.h`; the real signal is in expected dependency lists where `c_alias.h` remains literal without MS mode but resolves to `c.h` with MS mode, covering pragma token handling in minimized scans.

## `sources/llvm-project/clang/test/ClangScanDeps/print-timing.c`
Smoke test for `clang-scan-deps -print-timing` formatting on an empty compilation database. No source dependencies exist; the important contract is stderr timing columns (`wall time`, `process time`, `instruction count`) remaining machine-parseable.

## `sources/llvm-project/clang/test/ClangScanDeps/raw-strings.cpp`
Large lexical regression for dependency scanning through disabled raw-string-heavy code. `tu.c` contains many malformed-looking/raw-prefix/escaped-newline combinations that should not confuse include extraction; the expected headers distinguish cases that must be skipped (`header2.h`) from those still visible, so this is mainly a tokenizer robustness study.

## `sources/llvm-project/clang/test/ClangScanDeps/regular_cdb.cpp`
Baseline compile-database scan test without modules, validated under clang and clang-cl adapters and multiple thread counts/modes. The file only includes `header.h`, but check prefixes ensure each output target gets the right dependency set and that the scan does not accidentally generate `.d` files as a side effect.

## `sources/llvm-project/clang/test/ClangScanDeps/relative-filenames.c`
Verifies that compilation-database entries with relative `file` and relative command arguments are resolved against each entry’s `directory`. Two separate directories each include a distinct `head.h`; the test is important for consumers of `-format make`, where wrong cwd handling silently cross-wires dependencies.

## `sources/llvm-project/clang/test/ClangScanDeps/relative_directory.cpp`
Another path-resolution baseline, this time using a compilation database whose `directory` points to the workspace root and source files live under `Inputs`. The test cares that relative include dependencies appear correctly for both TUs, with optional Darwin SDK noise, and is mostly about `directory` semantics rather than scanning logic.

## `sources/llvm-project/clang/test/ClangScanDeps/removed-args.c`
Regression for command-line canonicalization: module and TU command lines must strip args that are invalid/noisy for explicit module builds (`-include`, debug/coverage/profile paths, module cache/session/pruning args, etc.). The visible file only shows the PCH-specific second half in detail, but together the checks document which argument classes are intentionally removed to stabilize module identity.

## `sources/llvm-project/clang/test/ClangScanDeps/resolve-executable-path.c`
Checks that a bare compiler name found via `PATH` is expanded to an absolute executable path in scan output, both from a compilation database and a literal command line. The synthetic symlinked tool `x86_64-w64-mingw32-clang` and single `source.c` make this a driver-path resolution regression.

## `sources/llvm-project/clang/test/ClangScanDeps/resource_directory.c`
Tests both resource-dir deduction strategies: deriving from compiler path (`modify-compiler-path`) and invoking the compiler (`invoke-compiler`). The source shown is mostly lit orchestration, but the integration role is important for matching Clang resource headers in scan-generated command lines; risk is platform/path sensitivity.

## `sources/llvm-project/clang/test/ClangScanDeps/response-file-clang-cl.c`
Validates that clang-cl style response files, including nested `@args_nested.rsp`, are expanded before argument adjustment, for both compilation-database and inline-command modes. The only source dependency is `include/header.h`; the key correctness point is preserving the qualified `/Fo.../tu.obj` output target in make-style deps.

## `sources/llvm-project/clang/test/ClangScanDeps/response-file.c`
Equivalent response-file regression for regular clang with `-verbatim-args`, ensuring expansion happens inside the scanner library rather than higher-level arg munging. The checked output confirms expansion of nested `@args_nested.txt`, normalized `-x c`, include path, and exact `file-deps` for `tu.c` and `include/header.h`.

## `sources/llvm-project/clang/test/ClangScanDeps/skipping-unmatched-if.c`
Negative preprocessing regression: skipping a disabled branch (`#if 0`) must still diagnose an unterminated conditional in `header1.h`. `header2.h` is intentionally normal to show the scanner stops on the real structural error rather than continuing with corrupted directive state.

## `sources/llvm-project/clang/test/ClangScanDeps/static-analyzer.c`
Ensures dependency scanning respects static-analyzer predefined state enough that `__clang_analyzer__`-guarded includes are visible. The file is compiled via separate clang and clang-cl inputs from a shared CDB, and both should list `analyze_header_input.h`; this matters for analyzer-mode correctness in dependency extraction.

## `sources/llvm-project/clang/test/ClangScanDeps/strip-visibility.c`
Checks that visibility-related args are stripped from explicit module command lines so the same module `A` is reused across TUs compiled with different `-fvisibility` settings. The dependency graph is trivial (`A.h`), but the integration role is module cache deduplication by removing ABI-irrelevant frontend flags from module identity.

## `sources/llvm-project/clang/test/ClangScanDeps/strip_diag_serialize.cpp`
Tiny regression that scanning should strip or neutralize diagnostic-serialization side effects enough not to emit “unable to open file” errors. The only visible source is `#warning "diagnostic"`; the important behavior is that the scan reports the TU cleanly despite compile commands that likely serialize diagnostics in the hidden fixture.

## `sources/llvm-project/clang/test/ClangScanDeps/submodule-order.c`
Checks deterministic ordering of submodule-derived `-fmodule-file` arguments regardless of include order in the TU. `tu.c` and `tu2.c` reverse includes of `Mod/SubMod1.h` and `Mod/SubMod2.h`; output JSON must be identical and keep `Indirect1` before `Indirect2`, guarding against hash/order instability.

## `sources/llvm-project/clang/test/ClangScanDeps/symlink.cpp`
Baseline non-module symlink dependency test: both the symlink path `Inputs/symlink.h` and real `Inputs/header.h` should appear in dependency output. This documents that plain dependency scanning preserves the inclusion spelling/path rather than collapsing everything to canonical realpaths.

## `sources/llvm-project/clang/test/ClangScanDeps/target-filename.cpp`
Multi-output naming regression for make-style scanning, covering normal clang and clang-cl compile databases. The important aspect is target naming in emitted deps (`a.o`, `b.o`, `last.o`, `clangcl-*.o`, etc.) rather than content semantics; Darwin checks tolerate `SDKSettings.json` noise.

## `sources/llvm-project/clang/test/ClangScanDeps/tu-buffer.c`
Exercises `-tu-buffer-path`, where the scanner is given a TU buffer path rather than a concrete `file` in the CDB command. The visible module graph (`root -> direct -> transitive`, plus textual `root/textual.h`) ensures the scanner can still discover normal module deps and record the synthetic TU as the translation-unit input.

## `sources/llvm-project/clang/test/ClangScanDeps/vfsoverlay.cpp`
Baseline VFS overlay scan test for both clang and clang-cl. The source includes `not_real.h`, which is expected to resolve through `vfsoverlay.yaml` to `Inputs/header.h`; this is a compact fixture for overlay-aware dependency extraction.

## `sources/llvm-project/clang/test/ClangScanDeps/visible-modules.c`
Tests `-emit-visible-modules`, separating a top-level module’s dependency graph from the subset actually visible to the TU through explicit submodule import/export. Modules `visible`, `invisible`, and `transitive` under sysroot headers make the distinction concrete; the final compile failure checks scanner visibility agrees with actual semantic lookup.

## `sources/llvm-project/clang/test/ClangScanDeps/working-directory-option.c`
Regression for `-working-directory` differing from the compilation database entry’s `directory`. `t.c` includes `h1.h` via `-I relative`, and the scan must resolve both against `DIR/cwd`; this is a path-resolution edge case that can silently misattribute dependencies if ignored.

## `sources/llvm-project/clang/test/CodeCompletion/GH125500.cpp`
Code-completion regression for overload presentation when one overload uses a parameter pack before a trailing non-pack template parameter. It tests both member and free `waldo` overload sets, checking `OPENING_PAREN_LOC`-scoped overload output and guarding against template-parameter-pack ordering bugs in signature rendering.

## `sources/llvm-project/clang/test/CodeCompletion/GH139019.cpp`
PCH-backed code-completion smoke test from a GitHub issue. `provider_t::emit(T*)` is declared in a header, precompiled into `1.pch`, and then used via `focus->emit(&data)`; the test exists mainly to ensure completion with included PCH context does not crash/regress.

## `sources/llvm-project/clang/test/CodeCompletion/Inputs/ModuleA/moduleA.h`
Fixture header for module-related completion tests. It exposes one symbol, `FROM_MODULE_A`, as a constant importable through a module/header bridge.

## `sources/llvm-project/clang/test/CodeCompletion/Inputs/comments.h`
Tiny fixture used to test completion inside comments in included files. Its only role is placing a stable “code completion here” comment marker inside `struct B`.

## `sources/llvm-project/clang/test/CodeCompletion/Inputs/import_moduleA.h`
Support header that textually includes `ModuleA/moduleA.h` and adds `FROM_HEADER`. It is useful for studying how completion sees both directly declared and imported-through-header constants.

## `sources/llvm-project/clang/test/CodeCompletion/Inputs/macros.h`
Macro fixture for completion tests: it defines object-like, function-like, variadic, undefined, and redefined-with-history macros. Important symbols are `FOO`, `BAR`, `IDENTITY`, `WIBBLE`, `DEAD_MACRO`, and `MACRO_WITH_HISTORY`; tests use it to verify macro visibility, history, and dead-macro handling.

## `sources/llvm-project/clang/test/CodeCompletion/Inputs/reserved.h`
System-header-style fixture for reserved identifier filtering. It provides reserved names (`__INTEGER_TYPE`, `_MyPrivateType`) and a normal exported typedef (`FLOATING_TYPE`), allowing completion tests to distinguish debugger-support/system-header behaviors.

## `sources/llvm-project/clang/test/CodeCompletion/PR9728.cpp`
Crash/regression test for completing after an incomplete nested-name specifier in a constructor declaration (`brokenfile_t (N::`). The only expected completion is forward-declared `SFoo`, so this mostly checks parser recovery inside a broken declarator.

## `sources/llvm-project/clang/test/CodeCompletion/accessibility-crash.cpp`
Crash test for lambda-local completion of inherited inaccessible members. Inside `Y` deriving from `X`, the completion list must include `pub`, `prot`, and inaccessible `priv` with correct tags, proving access checks and base-member enumeration do not crash in nested lambda contexts.

## `sources/llvm-project/clang/test/CodeCompletion/accessibility.cpp`
Broad accessibility matrix for code completion across `this`, temporary objects, qualified base access, unrelated qualifiers, nested classes, and multiply inherited accessible/inaccessible bases. Key symbols are `X`, `Unrelated`, `Outer::Inner`, `Accessible`, `Inaccessible`, and the expected `InBase`/`Inaccessible` annotations; this file is effectively the main behavioral spec for access-sensitive member completion.

## `sources/llvm-project/clang/test/CodeCompletion/after-function-equals.cpp`
Tests keyword completions after `=` in special member and ordinary function declarations. The main rule under test is where `default` and/or `delete` are valid across constructors, copy/move assignment, comparison operators, and free functions, with a C++20 note for `operator==`.

## `sources/llvm-project/clang/test/CodeCompletion/attr.cpp`
Extensive attribute-completion coverage across C++11 `[[...]]`, GNU `__attribute__`, `#pragma clang attribute`, MS `__declspec`/`[uuid]`, and deliberately unsupported OpenMP attribute namespaces. Important study points are namespace-sensitive suggestions (`gnu::used` vs `used`), language-mode gating, and filtering of attribute spellings based on syntax family.

## `sources/llvm-project/clang/test/CodeCompletion/auto.cpp`
Minimal parser/completion smoke test for `auto` deduction context. The file simply requests completion after `auto i =`, exercising expression-context completion rather than checking exact suggestions.

## `sources/llvm-project/clang/test/CodeCompletion/auto_type.c`
Checks that C mode offers GNU `__auto_type` in a declaration context inside a function body. The test is tiny but useful as a feature gate for nonstandard C completion keywords.

## `sources/llvm-project/clang/test/CodeCompletion/bracket-decl.c`
Completion test in an array bound expression. Local constant `len` and macro `PATHSIZE` should both be suggested, showing ordinary-name and macro completion cooperate in declarator subexpressions.

## `sources/llvm-project/clang/test/CodeCompletion/call.c`
C89 call-site overload/signature rendering regression for functions `f0` and `f1`, including recovery from unknown `g0` and too-many-args cases. The checks focus on which parameter is currently active in completion output rather than on C overloading.

## `sources/llvm-project/clang/test/CodeCompletion/call.cpp`
C++ overload-ranking and argument-position test spanning regular overloads, brace-init calls, template-dependent calls, and partial argument binding. Key symbols are overloaded `f`, `N::Y`, `X`, and template `foo`; study this for how completion prunes impossible overloads as argument information accumulates.

## `sources/llvm-project/clang/test/CodeCompletion/comments.cpp`
Smoke test proving completion requests inside line/block comments and inside an included header comment do not crash. The file mostly wires `comments.h` and local comment markers into three completion locations.

## `sources/llvm-project/clang/test/CodeCompletion/concepts.cpp`
C++20 concepts-aware completion test. Constraints `W/X/Y/Z` seed members like `aaa`, `bbb`, `www`, `xxx`, `yyy`, `zzz`; completion at `t.`, `t->`, and `T::` must surface only members justified by satisfied requirements, sometimes with fix-its, making this a strong semantic-filtering regression.

## `sources/llvm-project/clang/test/CodeCompletion/constexpr.cpp`
Regression ensuring constexpr function bodies are instantiated/evaluated enough for completion in dependent contexts. `S<f()>` should complete `type`, so the key dependency is compile-time evaluation of `f()` before code completion on the specialized template.

## `sources/llvm-project/clang/test/CodeCompletion/cpp23-explicit-object.cpp`
Large C++23 explicit-object-parameter completion suite. It covers member listing via explicit `this`, overload display for method pointers/calls, suppression of implicit member lookup without `self`, const/ref-qualified availability filtering, and known incorrect behavior noted in TODO comments around `(&A::foo)`.

## `sources/llvm-project/clang/test/CodeCompletion/crash-func-decl.cpp`
Recovery test for completion inside a broken function parameter type (`BB`). The test expects a normal type completion (`char`) rather than a crash, so it documents recovery behavior in `PCC_RecoveryInFunction`-like contexts.

## `sources/llvm-project/clang/test/CodeCompletion/crash-func-init.cpp`
Another recovery regression, this time inside a broken function-pointer return type (`flo`). Completion should still offer `float`, proving the parser keeps enough declarator context alive.

## `sources/llvm-project/clang/test/CodeCompletion/crash-if-directive.cpp`
Preprocessor recovery test for completion inside malformed macro-expanded `#if`/`#elif` directives. One location should complete successfully; another intentionally fails, so the study value is robustness around incomplete directive expressions.

## `sources/llvm-project/clang/test/CodeCompletion/crash-null-type.cpp`
Regression for structured-binding completion when the range expression is unresolved. Even though `y` is unknown, completion on `loopVa` should still offer `loopVar`, showing null/incomplete type information does not prevent local binding suggestions.

## `sources/llvm-project/clang/test/CodeCompletion/crash-skipped-bodies-template-inst.cpp`
Ensures completion-triggered template instantiation still skips nested function bodies appropriately while keeping the enclosing body analyzed. The warning expectation on the outer `if (x = 10)` but not the inner one is the key mechanism check; completion then confirms `make_func<int>()` remains visible.

## `sources/llvm-project/clang/test/CodeCompletion/ctor-initializer.cpp`
Very broad constructor-initializer completion matrix: member initializers, base initializers, try-block constructors, incomplete init-lists, template bases, and aggregate-like composition. Key behaviors are omission of already-used initializers, overload suggestions for base/member construction, and preferred-type output inside incomplete initializer expressions.

## `sources/llvm-project/clang/test/CodeCompletion/ctor-signature.cpp`
Tests constructor overload display for normal constructors, partial specializations, brace-init construction, initializer-list gaps, and aggregates with/designated initializers. This is mainly about signature formatting and active-argument selection in constructor contexts rather than member lookup.

## `sources/llvm-project/clang/test/CodeCompletion/desig-init.cpp`
C++20 designated-initializer completion suite across direct fields, nested fields, references, arrays, anonymous structs, templates, and function-call arguments receiving aggregates. Important study points are traversal through indirect fields/array elements/references and suppression of methods from designator completion lists.

## `sources/llvm-project/clang/test/CodeCompletion/deuglify.cpp`
Regression for “deuglifying” standard-library-like identifiers in completion rendering. Template parameters like `_Tp` and `__index` should display as `Tp`/`index` in user-facing signatures, while truly user-visible ugly members like `__stays_ugly` remain unchanged.

## `sources/llvm-project/clang/test/CodeCompletion/documentation.cpp`
Checks brief-comment extraction into completion results. Free function `T1`, class `T2`, member `T3`, field `T4`, and namespace `T5` each carry doc comments that should appear in completion text, making this the core documentation-string formatting test.

## `sources/llvm-project/clang/test/CodeCompletion/enable-if-attr-crash.cpp`
Crash regression around completion in the presence of `enable_if` attributes referencing parameters. The file ensures a nearby local variable (`fffffff`) is still suggested while parsing a call to `foo`, despite attribute-instantiated constraints.

## `sources/llvm-project/clang/test/CodeCompletion/end-of-file.cpp`
Ensures code completion works at the final character of a file with no trailing newline. The only symbol is alias `foo`; completion at bare `f` must not crash or truncate the last buffer character.

## `sources/llvm-project/clang/test/CodeCompletion/end-of-ident-macro.cpp`
Tests macro completion when the cursor is at the start, middle, or end of an identifier. `FUNC`, `FUNCTOR`, and `FUNCTION` must all remain visible, so this is mostly a token-boundary regression for macro names.

## `sources/llvm-project/clang/test/CodeCompletion/end-of-ident.cpp`
Equivalent token-boundary regression for ordinary identifiers and keywords. At `class cls`, both keyword `class` and type `classifier` should appear at various cursor offsets; after `class ` only `classifier` should remain, proving context-sensitive keyword suppression.

## `sources/llvm-project/clang/test/CodeCompletion/enum-preferred-type.cpp`
Preferred-type test for enum expressions. In comparisons and assignments involving `N::Color`, completion should prioritize/annotate `Red`, `Blue`, `Orange`, and variable `color` as `N::Color`, documenting enum-aware expected type propagation.

## `sources/llvm-project/clang/test/CodeCompletion/enum-switch-case-qualified.cpp`
Completion test for qualified enum constants in a `switch` over `M::N::C::Color`. The case-label completion list should offer the remaining enumerators with qualified names `N::C::...`, exercising scope rendering under nested namespaces and class enums.

## `sources/llvm-project/clang/test/CodeCompletion/enum-switch-case.c`
C-mode switch-case completion test. In a switch over `enum Color`, already-used cases are suppressed from the primary completion location; in an unrelated `unsigned` switch, normal symbols and enum constants coexist, showing context-sensitive but not over-constrained behavior.

## `sources/llvm-project/clang/test/CodeCompletion/enum-switch-case.cpp`
C++ counterpart for case-label completion with namespace-qualified enum values. It mainly checks that the remaining `N::Color` enumerators appear with full qualification and without duplicates already used in previous cases.

## `sources/llvm-project/clang/test/CodeCompletion/function-overloads.cpp`
Overload-list formatting test for nested function/constructor calls and ADL. It verifies active-argument indexing for overloaded `f`, constructor `A`, and ADL-found template `g`, while ensuring unrelated constructors are not suggested in ordinary call contexts.

## `sources/llvm-project/clang/test/CodeCompletion/function-templates.cpp`
Checks completion rendering for function templates and templated members. `std::sort`, `std::dyn_cast`, `Foo::getAs<T>()`, and `doSomething<T,U,V>` cover template-argument placeholders and typed signatures in both member and free-function contexts.

## `sources/llvm-project/clang/test/CodeCompletion/functions.cpp`
Very small namespace/global function completion test after leading `::`. It confirms overloaded `f` signatures are presented with placeholders and default arguments in a fully qualified lookup context.

## `sources/llvm-project/clang/test/CodeCompletion/if-const.cpp`
C++17/C++23 keyword/pattern completion regression around `if constexpr` and `if consteval`. The test distinguishes normal `if ` from `if !c`, ensuring `constexpr` is only offered where syntactically valid and `consteval` appears only in C++23 with proper pattern snippets.

## `sources/llvm-project/clang/test/CodeCompletion/ignore-ns-level-decls.cpp`
Tests `-no-code-completion-ns-level-decls`. Normal completion after `ns::` should show `bar`, `baz`, and `func`; with the flag, namespace-level decls are suppressed, making this a completion-filter configuration check.

## `sources/llvm-project/clang/test/CodeCompletion/included-files.cpp`
Large include-path completion suite covering quoted vs angled includes, `-isystem` vs `-I`, backslash handling under MS compatibility, Qt/framework heuristics for extensionless headers, and special casing of `include`/`Headers` directories. The file is effectively the spec for filesystem-based include completion filtering.

## `sources/llvm-project/clang/test/CodeCompletion/included-symlinks.cpp`
Checks include completion over symlinked headers and symlinked directories. Suggestions should include `foo.h`, `foobar.h`, and directory `myproj/`, so this guards against dropping symlink entries from filesystem enumeration.

## `sources/llvm-project/clang/test/CodeCompletion/incomplete-member.cpp`
Negative test for member completion on a pointer to an incomplete type. Completion after `f->` should yield nothing and not crash, which documents strictness around incomplete record members.

## `sources/llvm-project/clang/test/CodeCompletion/incomplete-ret-type.cpp`
Recovery test where return/parameter types are incomplete or unresolved, but completion in parameter position should still offer normal visible names/types. `int`, `int_typedef`, and `int_value` are the expected baseline suggestions.

## `sources/llvm-project/clang/test/CodeCompletion/incrememal-mode-completion-no-error.cpp`
Checks that incremental-extensions mode can suppress noisy output for a syntactically incomplete top-level declaration (`void foo(`). The `wc -c` check expects zero bytes, so this is more about quiet failure mode than semantic completion.

## `sources/llvm-project/clang/test/CodeCompletion/incremental-top-level.cpp`
Simple top-level incremental completion smoke test. With `-fincremental-extensions`, a prior declaration `foo` should still be completable from a trailing `f`.

## `sources/llvm-project/clang/test/CodeCompletion/inside-macros.cpp`
Regression for code completion positions inside a macro-expanded token (`ID(input_var)`). Completion at start/middle/end of `input_var` should still find the original local variable, showing macro source mapping is preserved.

## `sources/llvm-project/clang/test/CodeCompletion/invalid-initialized-class.cpp`
Recovery test that member completion on an object variable still works even if its initialization is invalid or missing. `Foo` has member `abc`, and both `Foo foo; foo.` and `Foo foo = garbage(); foo.` should complete `abc` despite surrounding semantic errors.

## `sources/llvm-project/clang/test/CodeCompletion/keywords-cxx20.cpp`
C++20 keyword/pattern completion coverage for modules, exports, `char8_t`, `requires`, and coroutine keywords. The file uses actual module syntax plus constrained declarations to verify context-sensitive exposure of new language constructs.

## `sources/llvm-project/clang/test/CodeCompletion/keywords.cpp`
Large pre-C++20/C++11 keyword-completion matrix across top level, parameter lists, class qualifiers, function qualifiers, static members, and overrides. The key study value is context-sensitive filtering: e.g. `final` only in class/member-qualifier positions, `noexcept` only on functions, and top-level availability of `constexpr`, `thread_local`, and patterns.

## `sources/llvm-project/clang/test/CodeCompletion/lambdas.cpp`
Pattern-completion test for generating lambda skeletons from function-wrapper types such as `function<void(int,double)>` and `unique_function<void()>`. It also checks member-call signatures of ordinary and generic lambdas, so it covers both insertion patterns and callable-object completion rendering.

## `sources/llvm-project/clang/test/CodeCompletion/macros-in-modules.c`
Ensures macro completion still sees macros provided by module headers. `foo.h` defines `FOO_MACRO` inside module `Foo`; completion at `int x =` should list it both with and without `-fmodules`, which matters because module imports can hide textual macro provenance.

## `sources/llvm-project/clang/test/CodeCompletion/macros.c`
Comprehensive macro-completion regression using the `macros.h` fixture, both textually included and precompiled into a PCH. It tests ordinary member-name completion inside `IDENTITY(color)`, switch-case macro suggestions, and `#ifdef` macro-name completion, including undefined/dead macro history behavior.

## `sources/llvm-project/clang/test/CodeCompletion/member-access-qualifiers.cpp`
Checks member completion when a derived class hides a base member with cv-qualified overload differences. `deque::size() const` should be the visible preferred result, while inaccessible base `deque_base::size()` still appears marked `Hidden,InBase,Inaccessible`.

## `sources/llvm-project/clang/test/CodeCompletion/member-access.c`
C member-access completion baseline plus fix-it generation for `.` vs `->` mismatches and array-to-pointer decay. The file covers direct pointer access, incorrect operator usage, cast/comma-expression bases, and array member access; it is the core C-side spec for member-access fix-it hints.

## `sources/llvm-project/clang/test/CodeCompletion/member-access.cpp`
Major C++ member-access suite covering inheritance, `operator->`, dependent bases, template aliases, overload resolution by cv/ref qualifiers, fix-its, recovery expressions, and member lookup through dependent smart pointers/nested classes. This is one of the central completion behavior specs; key risk areas are hidden-base members, dependent-type lookup, and preserving correct return-type-sensitive overload pruning.

## `sources/llvm-project/clang/test/CodeCompletion/namespace-alias.cpp`
Tests completion after `namespace New =` inside `N2`, where only namespace-like entities should be suggested. The presence of class `N3` outside and alias `I4` inside helps verify correct filtering between types and namespaces/aliases.

## `sources/llvm-project/clang/test/CodeCompletion/namespace.cpp`
Simple namespace-definition completion test. After `namespace ` inside `N2`, existing inner namespaces `I1` and `I5` should be suggested, documenting namespace-name lookup in declaration contexts.

## `sources/llvm-project/clang/test/CodeCompletion/nested-name-specifier.cpp`
Baseline completion for a nested-name specifier `N::`. It must surface both declarations from split namespace definitions (`A`, `B`, `M`), ensuring merged namespace contents are visible.

## `sources/llvm-project/clang/test/CodeCompletion/offsetof.cpp`
Detailed `__builtin_offsetof` completion suite for record fields, nested records, arrays, references, inherited members, anonymous unions/structs, `using` shadows, and bit-field filtering. Key study notes are that methods must never appear, indirect fields from anonymous members should, and bit-fields are excluded because they are invalid `offsetof` designators.

## `sources/llvm-project/clang/test/CodeCompletion/operator.cpp`
Checks completion after the keyword `operator` in a function scope. Suggestions include conversion targets (`Float`, `Integer`, `T`, `short`) and operator symbols like `+`, demonstrating mixed type/operator completion in conversion-function syntax.

## `sources/llvm-project/clang/test/CodeCompletion/ordinary-name-cxx11.cpp`
Massive ordinary-name completion matrix in GNU++11, covering expression, top-level, class, and RTTI/no-RTTI contexts with patterns enabled. It documents which keywords/patterns/types/names appear in each syntactic position, including C++11-specific additions like `auto`, `decltype`, `nullptr`, `thread_local`, and `using =`.

## `sources/llvm-project/clang/test/CodeCompletion/ordinary-name.c`
C ordinary-name completion test with system-header filtering and debugger-support mode. Reserved/system identifiers like `__INTEGER_TYPE` are normally suppressed but reappear with `-fdebugger-support`, while visible locals/types/macros remain suggested.

## `sources/llvm-project/clang/test/CodeCompletion/ordinary-name.cpp`
GNU++98 counterpart to the ordinary-name completion matrix. It largely mirrors the C++11 test but intentionally lacks newer constructs such as `auto`, `constexpr`, `noexcept`, `using =`, and `nullptr`, so it serves as an era-specific expectation file.

## `sources/llvm-project/clang/test/CodeCompletion/overrides.cpp`
Override-completion suite for derived classes. It checks generated override patterns in class bodies, suppression once an override already exists, correct inclusion of `noexcept` from base declarations, and availability even inside local classes under error recovery.

## `sources/llvm-project/clang/test/CodeCompletion/paren_locs.cpp`
Regression for `OPENING_PAREN_LOC` reporting in overload completion, across normal calls, macro-expanded calls, constructors, temporary construction, and `new`. The file is about source-location fidelity rather than suggestion content.

## `sources/llvm-project/clang/test/CodeCompletion/patterns.cpp`
Pattern-completion coverage for loop control statements, return statements based on function return type, and `else`/`else if` insertion after braced/unbraced `if`. This is essentially the template-snippet spec for common control-flow completions.

## `sources/llvm-project/clang/test/CodeCompletion/pragma-macro-token-caching.c`
Regression for token caching around `_Pragma` inside macros. After expanding `Outer(__extension__({ _Pragma(...) }))`, completion should still see local variable `param`, including in a variant where `_Pragma` is ill-formed, so the focus is lexer/token-cache resilience.

## `sources/llvm-project/clang/test/CodeCompletion/preamble.c`
Index-based code-completion test in editing mode with a preamble. It includes `some_struct.h`, declares `struct X x;`, and completes `x.`; the check ensures preamble reuse still exposes member `m` correctly.

## `sources/llvm-project/clang/test/CodeCompletion/preferred-type.cpp`
Tiny preferred-type regression for boolean conditions in `if`, `while`, and `for`. Completion at those positions should report preferred type `_Bool`, documenting expected-type propagation into conditional expressions.

## `sources/llvm-project/clang/test/CodeCompletion/qualifiers-as-written.cpp`
Tests that completion preserves qualifiers exactly as written in signatures rather than canonicalizing them away. `foo::type`, `::foo::type`, `::foo::foo::type`, `bar`, `ns::bar`, and `ns::baz` are used to verify output formatting stability for member and free-function completions.
