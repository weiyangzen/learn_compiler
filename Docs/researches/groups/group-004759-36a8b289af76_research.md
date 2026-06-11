## `sources/llvm-project/clang/bindings/python/clang/cindex.py`
Purpose: the main Python `ctypes` binding layer for libclang, exposing AST, type, token, diagnostic, code-completion, compilation-database, rewriting, and printing-policy APIs in a Pythonic surface. Important symbols include `Config`/`conf` for dynamic library loading and compatibility checks, `FUNCTION_LIST` for ABI registration, wrapper types such as `Index`, `TranslationUnit`, `Cursor`, `Type`, `Diagnostic`, `Token`, and large enum mirrors like `CursorKind`/`TypeKind`; dependencies are `ctypes`, `enum`, `os`, `sys`, `warnings`, and a matching `libclang` shared library. Integration role: this file is the package’s operational core, and tests/examples mostly exercise behavior defined here. Risks/study notes: lifetime management is manual and explicitly fragile in comments, many wrappers cache values or retain TU references to avoid use-after-free, compatibility depends on `FUNCTION_LIST` matching the loaded libclang ABI, and several transitional deprecations (`_CXUnsavedFile`, `SPELLING_CACHE`, old enum string forms) are preserved for compatibility.

## `sources/llvm-project/clang/bindings/python/examples/cindex/cindex-dump.py`
Purpose: CLI example that parses a source file and pretty-prints diagnostics plus a recursive cursor tree. Important symbols are `get_diag_info`, `get_cursor_id`, `get_info`, and `main`; dependencies are `clang.cindex.Index`, `pprint`, and `optparse`. Integration role: demonstrates end-user traversal of `TranslationUnit.diagnostics`, `Cursor.get_children()`, and definition/USR/location APIs. Risks/study notes: `get_cursor_id` uses a mutable default list and linear scans, so ID generation is intentionally slow and stateful across calls.

## `sources/llvm-project/clang/bindings/python/examples/cindex/cindex-includes.py`
Purpose: CLI example that emits a Graphviz DOT include graph from libclang include callbacks. Important symbols are `main` and its local `name()` helper; dependencies are `clang.cindex.Index`, `sys.stdout`, and `optparse`. Integration role: showcases `TranslationUnit.get_includes()` and `FileInclusion` objects rather than AST traversal. Risks/study notes: output quoting is simplistic, input file emission relies on `is_input_file`, and the script has no output-file/error-format options.

## `sources/llvm-project/clang/bindings/python/pyproject.toml`
Purpose: packaging/build metadata for publishing the Python bindings as project `clang`. Important configuration: Hatchling + `hatch-vcs`, Python `>=3.8`, dynamic versioning from LLVM Git tags via `tag-pattern`, and generated `clang/_version.py`. Integration role: defines wheel/sdist build behavior independent of CMake-driven in-tree tests. Risks/study notes: version resolution depends on VCS metadata and parent-directory search, so source exports without Git context may need special handling.

## `sources/llvm-project/clang/bindings/python/tests/CMakeLists.txt`
Purpose: integrates the Python unittest suite into the LLVM/Clang CMake build as `check-clang-python`. Important configuration: sets `CLANG_NO_DEFAULT_CONFIG=1`, points `LIBCLANG_LIBRARY_PATH` at built `libclang`, runs `python -m unittest discover`, and conditionally disables tests for PIC-off, sanitizers, Windows, AIX, several architectures, and cross-compiles. Integration role: bridges the Python package tests to LLVM’s native test target graph. Risks/study notes: gating is conservative and platform-specific; skipped coverage on multiple targets means binding regressions can remain untested there.

## `sources/llvm-project/clang/bindings/python/tests/__init__.py`
Purpose: empty package marker for test discovery. Dependencies/integration: lets `unittest discover` treat the directory as a package. Risks/study notes: no logic.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/a.inc`
Purpose: small include fixture containing comma-separated integers. Integration role: used by token/file/location tests that exercise inclusion through `#include` inside array initializers. Risks/study notes: content is intentionally trivial; behavior under test is include/file mapping, not parsing complexity.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/b.inc`
Purpose: duplicate numeric include fixture parallel to `a.inc`. Integration role: lets tests distinguish identical contents coming from different physical include files. Risks/study notes: equality tests rely on file identity rather than textual content.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/compile_commands.json`
Purpose: fixture compilation database with one entry for `project.cpp` and two variants for `project2.cpp`. Important configuration: exercises `directory`, `command`, and `file` fields, including `-DFEATURE=1`; dependencies are libclang’s compilation database loader and command-line normalization. Integration role: feeds `CompilationDatabase`/`CompileCommands` tests. Risks/study notes: tests assume libclang expands `clang++` into arguments including `--driver-mode=g++`, so behavior is somewhat coupled to libclang parsing conventions.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/header1.h`
Purpose: guarded header that includes `header3.h`. Integration role: include-graph and multiple-include-guard behavior fixture. Risks/study notes: paired with repeated inclusion in `include.cpp` to observe guarded-header semantics.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/header2.h`
Purpose: second guarded header also including `header3.h`. Integration role: creates a shared-include fan-in for inclusion tests. Risks/study notes: symmetry with `header1.h` helps isolate duplicate-include behavior.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/header3.h`
Purpose: intentionally unguarded header declaring `void f();`. Integration role: negative fixture contrasting with guarded headers. Risks/study notes: comment documents the test intent; repeated inclusion should remain observable.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/hello.cpp`
Purpose: minimal parseable C++ file calling `printf`. Integration role: basic `Index.parse` success fixture. Risks/study notes: depends on system header resolution for `stdio.h`, so it is closer to a real parse than pure unsaved-buffer tests.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/include.cpp`
Purpose: include-order fixture that repeats `header1.h` and includes `header2.h`. Integration role: supports inclusion traversal and include-guard-related behavior. Risks/study notes: duplicate include is deliberate, making it useful for checking whether callbacks reflect source inclusion structure.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/parse_arguments.c`
Purpose: tiny C source with two global declarations. Integration role: likely used by helper utilities to validate parse-argument plumbing or cursor lookup order. Risks/study notes: no complexity beyond stable, named declarations.

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/testfile.c`
Purpose: source fixture including `a.inc` and `b.inc` into two arrays. Integration role: used for `File`, `SourceLocation`, and `SourceRange` tests where cross-file identity matters. Risks/study notes: same numeric contents in both includes make file-disambiguation the real test target.

## `sources/llvm-project/clang/bindings/python/tests/cindex/__init__.py`
Purpose: empty package marker for `tests.cindex`. Integration role: enables relative imports like `.util` in test modules. Risks/study notes: no runtime logic.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_access_specifiers.py`
Purpose: verifies `Cursor.access_specifier` mapping for C++ class members. Important symbols are `AccessSpecifier`, `get_tu`, and `get_cursor`; dependencies are the binding’s C++ parsing and helper utilities. Integration role: targeted coverage for `clang_getCXXAccessSpecifier` exposure through `Cursor`. Risks/study notes: confirms class cursors return `INVALID`, so callers should not assume only member cursors use the enum.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_cdb.py`
Purpose: exercises compilation database loading, lookup, iteration, pathlike support, and reference lifetime. Important symbols are `CompilationDatabase`, `CompilationDatabaseError`, fixture `compile_commands.json`, and GC-based lifetime checks. Integration role: validates the `ClangObject` wrappers around libclang’s tooling database API. Risks/study notes: stderr is manually redirected for failure-path tests, Windows is skipped, and several assertions depend on libclang command normalization details.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_code_completion.py`
Purpose: validates code-completion results, deprecation compatibility, availability classification, pathlike support, and completion chunk spelling caches. Important symbols include `TranslationUnit.codeComplete`, `CompletionChunkKind`, `CompletionString.AvailabilityKindCompat`, and deprecated global `SPELLING_CACHE`. Integration role: covers one of the more stateful wrapper areas, including diagnostic access and transitional APIs. Risks/study notes: tests explicitly lock in deprecation warning counts and old camelCase string forms, so compatibility-layer changes will break them quickly.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_comment.py`
Purpose: checks raw and brief comment extraction from cursors when the TU is parsed with brief-comment support enabled. Important symbols are `TranslationUnit.PARSE_INCLUDE_BRIEF_COMMENTS_IN_CODE_COMPLETION`, `raw_comment`, and `brief_comment`. Integration role: validates comment-text plumbing through cursor APIs. Risks/study notes: behavior depends on parse options; without the flag, equivalent assertions may not hold.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_cursor.py`
Purpose: broad, high-value coverage of `Cursor` behavior: traversal, identity, lifetime retention, C++ method/property queries, enum handling, annotations, token mapping, template arguments, pretty printing, binary operators, null cursors, and more. Important symbols span `CursorKind`, `TypeKind`, `BinaryOperator`, `PrintingPolicy`, `conf.lib.clang_getNullCursor`, and helper functions from `.util`. Integration role: this is the central behavioral regression suite for the binding surface implemented in `cindex.py`. Risks/study notes: it is heavily libclang-version-sensitive, mixes C/C++/ObjC modes, relies on helper cursor search semantics, and includes GC/segfault-avoidance checks that specifically guard the wrapper’s ownership model.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_cursor_kind.py`
Purpose: verifies enum membership and classification helpers on `CursorKind`. Important symbols are `CursorKind.get_all_kinds()` and predicate methods like `is_declaration()`/`is_statement()`. Integration role: ensures Python enum mirrors and libclang group-classification helpers stay coherent. Risks/study notes: special cases for preprocessing/translation-unit/overload candidates are encoded explicitly, so additions in libclang may require test updates.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_cursor_language.py`
Purpose: checks `Cursor.language` for C, C++, and Objective-C entities. Important symbols are `LanguageKind` and helper parsing functions. Integration role: validates `clang_getCursorLanguage` exposure. Risks/study notes: ObjC parsing requires libclang support for the supplied syntax/environment.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_diagnostics.py`
Purpose: validates diagnostic severity, location, spelling, fix-its, ranges, category, options, child diagnostics, and string formatting. Important symbols are `Diagnostic` properties and `format()`. Integration role: covers the wrapper’s conversion of structured libclang diagnostics into Python sequences and strings. Risks/study notes: some expected messages are regex-matched, acknowledging platform/version wording variation; one FIXME notes missing note diagnostics for a scenario.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_enums.py`
Purpose: meta-tests every `BaseEnumeration` subclass against libclang enum values parsed from `include/clang-c/Index.h`. Important symbols are `BaseEnumeration.__subclasses__()`, `TranslationUnit.from_source`, and the `cenum_to_pythonenum` map. Integration role: this is the ABI drift detector ensuring Python enum definitions match C header values exactly. Risks/study notes: it intentionally parses `Index.h` as C++ due a noted libclang issue, and any new upstream enum constant requires binding updates here and in `cindex.py`.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_environment_variable.py`
Purpose: verifies that `LIBCLANG_LIBRARY_FILE` and `LIBCLANG_LIBRARY_PATH` environment variables influence `Config` loading correctly, including failure paths. Important symbols are `reset_import_and_get_fresh_config()`, `unittest.mock.patch.dict`, and `Config.lib`. Integration role: tests module-level configuration state and import-time environment capture. Risks/study notes: it must purge `sys.modules` to reset class state, highlighting that `Config` is globally stateful.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_exception_specification_kind.py`
Purpose: validates exception specification classification on both `Cursor` and `Type`. Important symbols are `ExceptionSpecificationKind`, recursive `find_function_declarations`, and C++14 parsing flags. Integration role: covers newer C++ exception-spec metadata bindings. Risks/study notes: helper uses a mutable default accumulator, which is safe in this single-test use but generally brittle.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_file.py`
Purpose: checks `File` string/repr/equality behavior and `_CXUnsavedFile` deprecation warnings. Important symbols are `File.from_name`, `TranslationUnit.from_source`, `_CXUnsavedFile`, and include-based fixtures. Integration role: validates file-handle identity semantics distinct from filename strings. Risks/study notes: `test_file_eq_in_memory` first creates an unsaved TU but then rebinds `tu` to a disk-based TU, so the equality assertions only exercise persisted-file behavior.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_index.py`
Purpose: smoke-tests `Index.create()` and `Index.parse()` on both direct filename and command-argument forms. Important symbols are `Index` and `TranslationUnit`. Integration role: minimal entry-point coverage for the top-level API. Risks/study notes: intentionally shallow; it proves construction/parsing success, not semantic correctness.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_lib.py`
Purpose: statically verifies that every `clang_*` function invoked in `clang.cindex` is present in `FUNCTION_LIST`. Important symbols are Python `ast` parsing and `clang.cindex.FUNCTION_LIST`. Integration role: protects the registration table from omissions that would yield runtime ABI failures. Risks/study notes: it only catches direct call spellings present in the Python AST; dynamically constructed or indirect accesses would not be covered.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_linkage.py`
Purpose: checks `Cursor.linkage` for no-linkage, internal, unique-external, and external cases in C++. Important symbols are `LinkageKind` and helper cursor lookup. Integration role: validates `clang_getCursorLinkage` mapping. Risks/study notes: anonymous-namespace behavior is specifically used to produce `UNIQUE_EXTERNAL`.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_location.py`
Purpose: validates source locations/extents, file-offset and line/column translation, equality/ordering, cross-TU comparisons, and system-header detection. Important symbols are `SourceLocation`, `SourceRange`, `Cursor.from_location`, `TranslationUnit.get_file/get_location`, and include fixtures. Integration role: exercises one of the most foundational abstractions used by diagnostics, cursors, and tokens. Risks/study notes: ordering across different TUs is asserted for equivalent file content, so behavior is tightly coupled to libclang’s source-order semantics.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_rewrite.py`
Purpose: verifies `Rewriter` text insertion, replacement, deletion, and flush-to-disk behavior on a temporary file. Important symbols are `Rewriter.create`, `SourceLocation`, `SourceRange`, and `overwrite_changed_files()`. Integration role: covers the relatively isolated rewriting wrapper around `clang::Rewriter`. Risks/study notes: tests use real filesystem writes and assume simple single-line source offsets.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_source_range.py`
Purpose: checks `SourceRange.__contains__` semantics, equality, and range behavior spanning included files. Important symbols are `create_range`, `SourceLocation.from_position`, and `TranslationUnit.from_source` with unsaved include content. Integration role: validates a Python-side helper behavior (`__contains__`) layered atop libclang range endpoints. Risks/study notes: inclusion of a location from `numbers.inc` inside a range anchored in `main.c` is a notable edge case worth remembering.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_tls_kind.py`
Purpose: validates `Cursor.tls_kind` for standard C++ `thread_local`, C `_Thread_local`, and MSVC-style `__declspec(thread)` under different compatibility versions. Important symbols are `TLSKind` and parser flags controlling MS extensions/targets. Integration role: covers TLS-specific metadata binding and cross-target parsing behavior. Risks/study notes: expectations differ between MSVC compatibility versions 18 and 19, so this test encodes target-sensitive semantics rather than pure syntax.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_token_kind.py`
Purpose: smoke-tests the `TokenKind` enum registration, lookup, and `repr`. Important symbols are `TokenKind.from_value` and `repr(TokenKind.LITERAL)`. Integration role: low-level sanity check for token enum mirroring. Risks/study notes: shallow by design; deeper token behavior is covered elsewhere.

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_tokens.py`
Purpose: validates translation-unit tokenization, token-to-cursor mapping, token locations/extents, and null-cursor translation to `None`. Important symbols are `TranslationUnit.get_tokens`, `Token.kind/location/extent/cursor`, `SourceRange`, and `CursorKind`. Integration role: checks the token wrapper plus the `TokenGroup` lifetime model indirectly. Risks/study notes: assertions depend on exact token splits and extent offsets, so parser/tokenizer changes in libclang can surface here quickly.
