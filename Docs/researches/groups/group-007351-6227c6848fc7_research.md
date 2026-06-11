## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/cursorhandler.py`
Purpose: concrete `ClangHandler` for AST `CursorKind` nodes, turning declarations/expressions/macros into `typedesc` IR objects consumed later by codegen. Important entrypoints are `parse_cursor()`, declaration handlers like `FUNCTION_DECL`, `TYPEDEF_DECL`, `VAR_DECL`, `STRUCT_DECL`/`UNION_DECL`, and macro/literal helpers such as `_literal_handling()` and `MACRO_DEFINITION()`.

Dependencies and integration: tightly coupled to `clang.cindex` cursor/type/token APIs, `typedesc` model classes, and registry helpers inherited from `handler.py`. The file is the main bridge from libclang cursors to ctypeslib’s internal type graph, including record layout repair via `_fixup_record()`, padding synthesis via `_make_padding()`, and bitfield normalization via `_fixup_record_bitfields_type()`.

Risks/study notes: many `FIXME`/bug-workaround paths reflect libclang instability, especially for unexposed types, anonymous fields, token extents, integer literal evaluation, raw strings, macros, and incomplete/flexible arrays. `VAR_DECL()` registers a `typedesc.Variable` but returns `True`, so downstream behavior must rely on registry side effects rather than return values.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/handler.py`
Purpose: abstract base utilities for cursor/type handlers plus shared exceptions (`CursorKindException`, `InvalidDefinitionError`, `InvalidTranslationUnitException`, `DuplicateDefinitionException`). Core services are registry forwarding, comment/location attachment, name normalization, type classification, and default fallback dispatch.

Important symbols: `get_unique_name()` prefixes record/class names (`struct_`, `union_`, `class_`), handles anonymous declarations, and is central to stable codegen ordering and deduplication. `_make_unknown_name()` derives synthetic names for anonymous nested records; `__getattr__()` turns unknown handlers into logged `_do_nothing()` calls.

Dependencies/integration: expects a parser object exposing registration, `parse_cursor`, `parse_cursor_type`, and `ctypes` type metadata. Risks include name synthesis being highly policy-driven and dependent on libclang anonymous-node behavior; incorrect naming would ripple into registry collisions, ordering bugs, and broken generated references.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/typedesc.py`
Purpose: internal IR for parsed C entities. `T` is the common base; subclasses model arguments, macros, aliases, functions, function types, typedefs, pointers, arrays, records, fields, enums, variables, and unresolved identifiers.

Important symbols: `Function`/`FunctionType` inherit `_HasArgs`; `Structure` and `Union` expose paired `StructureHead`/`StructureBody`; `Field` carries layout metadata (`offset`, `bits`, `is_bitfield`, `is_padding`, `is_anonymous`). `UndefinedIdentifier` preserves macro bodies that could not be reduced to concrete values.

Integration role: all handlers build and register these objects, and later codegen/tests reason over their sizes, names, comments, and member lists. Study note: `Argument` stores its type in `typ` while `Field`/`Typedef` use `type`/`typ`; the model is simple but not fully uniform.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/typehandler.py`
Purpose: `TypeKind` counterpart to `cursorhandler.py`, translating libclang types into `typedesc` nodes. `parse_cursor_type()` dispatches by `TypeKind.name`; `init_fundamental_types()` installs shared handlers for builtin scalar kinds.

Important symbols: `_handle_fundamental_types()`, `POINTER()`, `_array_handler()`, `FUNCTIONPROTO()`, `FUNCTIONNOPROTO()`, `RECORD()`, and `UNEXPOSED()`. Pointer handling is especially important because it resolves forward declarations and falls back to a fake `FundamentalType('None', 1, 1)` on `InvalidDefinitionError`.

Dependencies/integration: relies on parser registry to reuse already-seen declarations and on `cursorhandler` to parse missing declaration cursors. Risks/study notes: unsupported `TypeKind`s are only listed in comments, not implemented; forward-declaration and invalid-definition recovery is intentionally lossy.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/util.py`
Purpose: helper utilities for tests and codegen. It provides in-memory TU creation (`get_tu()`), recursive cursor search (`get_cursor()`, `get_cursors()`), the `log_entity` decorator, and small helpers for macro-body inspection and C float literal parsing.

Important symbols: `_c_literal_regex` plus `from_c_float_literal()` reduce token strings to normalized numeric text; `contains_undefined_identifier()` and `body_is_all_string_tokens()` help downstream macro emission policy. `ADict` gives dict-backed attribute access for generated namespaces.

Integration/risk: this module is imported both by handlers and tests, so behavior changes affect logging, namespace ergonomics, and literal recognition. Study note: `token_is_string()` assumes iterable tokens with matching delimiters, so macro string token detection is intentionally heuristic.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/experimental/byref_at.py`
Purpose: exploratory ctypes recreation of CPython’s internal `PyCArgObject` layout for `byref()` argument objects. It defines `value` as a `Union`, `PyCArgObject` as a `Structure`, asserts its size matches `type(byref(c_int())).__basicsize__`, and prints offsets/fields.

Dependencies/integration: standalone experimental script using raw `ctypes` and CPython object layout assumptions; not wired into the main parser/codegen flow. Risks are high: it depends on interpreter internals, `object.__basicsize__`, and layout details that are ABI- and version-sensitive.

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/library.py`
Purpose: dynamic library loader/symbol enumerator abstraction. `LibraryMeta.__call__()` chooses `WinDLL`, `CDLL`, or a custom `Library` instance backed by `nm`, and `Library._get_symbols()` records exported symbol names to addresses.

Important symbols: `LibraryMeta`, `Library.__getattr__`, and `__symbols`. On Unix, if a concrete path exists and `mode != RTLD_GLOBAL`, it shells out to `nm --dynamic --defined-only`.

Integration/risk: used by tests/codegen to bind parsed functions to real shared libraries when available. Risks include dependence on external `nm`, Darwin special casing, symbol-kind filtering (`T/D/G/R/S` only), and returning addresses as strings rather than callable handles.

## `sources/lttng-tools/tests/vendor/ctypeslib2/pyproject.toml`
Purpose: primary packaging/build metadata for the vendored `ctypeslib2` Python project. It declares a setuptools backend, `clang>=11` runtime dependency, `clang2py` console entrypoint, explicit package list, and packaged template data files.

Important configuration: dynamic versioning via `setuptools_scm`, Black line length 120, Pylint max line length 120, and coverage `relative_files = true`. Integration role: this is the canonical modern build config; `setup.py` is just a compatibility shim.

## `sources/lttng-tools/tests/vendor/ctypeslib2/setup.py`
Purpose: minimal setuptools trampoline. It imports `setup` and invokes it under `__main__`.

Integration/risk: legacy tooling compatibility only; real metadata lives in `pyproject.toml`. Very low logic surface.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test.sh`
Purpose: ad hoc test runner script. It sets `PYTHONPATH`, builds `test/data/test-callbacks.so` with `gcc`, then runs every `test/*.py` under both `python2` and `python3` except helper modules.

Dependencies/integration: depends on `readlink -f`, GCC, shared-library compilation flags, and both Python runtimes. Risk/study note: this reflects historical dual-version support and is not hermetic; it writes to `/tmp/ctypeslib` and assumes local toolchain availability.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/__init__.py`
Purpose: test package bootstrap and discovery helper. It selects `unittest2` for Python < 2.7, otherwise stdlib `unittest`, and exposes `alltests()` via `discover('test/')`.

Integration: mainly supports running the vendored suite directly. Study note: metadata and Python-version branches confirm the suite still carries Python 2 compatibility baggage.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-basic-types.c`
Purpose: fixture for fundamental typedef translation and cross-arch size checks. It defines `my__quad_t` plus aliases for scalar and pointer types (`_char`, `_short`, `_int`, `_uint`, `_long`, `_ulong`, `_double`, `_longdouble`, `_float`, `_ptr`).

Integration: consumed by size/type tests and CLI tests to verify typedef emission and target-specific widths. Risk is low; it is intentionally minimal.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-bitfield.c`
Purpose: dense fixture for bitfield layout/pathology coverage. It defines many structs (`bytes4`, `bytes3`, `complex*`, `anonfield*`) covering packed bitfields, anonymous bitfields, mixed-width fields, and cases where ctypes packing diverges from compiler layout.

Integration role: directly exercises `_fixup_record_bitfields_type()` and padding logic in `cursorhandler.py`. Study note: comments describe expected compiler behavior and known ctypes mismatch cases; this file is effectively the specification for several record-layout hacks.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-callbacks.c`
Purpose: fixture for function-pointer and callback support. It exports `twice`, a global function pointer `ptwice`, a function returning a function pointer, a typedef’d callback type `func_type`, a callback invoker `call_func`, and a struct with callback fields consumed by `call_cbs`.

Integration: used by codegen tests plus the shared-library build step in `test.sh`. Important ABI surface is function pointer typedefs, fields, and call signatures.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-cpp.cpp`
Purpose: C++ fixture for namespaces, classes, access specifiers, methods, and inheritance. It defines `MySpace::Simple`, `MySpace::Classy`, `Base`, and `Extended : Base`.

Integration/risk: exercises namespace traversal and record flattening of base-class fields. Study note: method bodies and access specifier nodes exist mainly to confirm they do not break class layout parsing; comments in tests show some C++ cursor kinds remain only logged as unhandled.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-enum.c`
Purpose: enum fixture with named, nameless, and typedef’d anonymous enums, plus an included typedef’d enum/struct via `test-enum.h`. It also declares global `SS s`.

Integration: used for enum value emission, enum-type ordering, include handling, and typedef resolution. Risks are mostly around anonymous naming and generation order.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-enum.h`
Purpose: header dependency for enum/struct ordering tests. It defines typedef `E` for an anonymous enum and `SS` as a struct containing `E`.

Integration: validates that included enum types are emitted before dependent struct fields. Small but important ordering fixture.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-error1.c`
Purpose: negative fixture including malformed header `test-error1.h` and then declaring `SS s` plus an enum. Its role is to ensure translation-unit diagnostics surface through CLI/parser paths.

Integration: consumed by error-handling tests rather than normal codegen. No meaningful ABI content beyond the intentional failure.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-error1.h`
Purpose: intentionally invalid header. It starts with a valid typedef’d enum `E`, then injects garbage tokens (`axasxas`, `N LN LNKLNLN`, malformed preprocessor line) before a struct typedef `SS`.

Integration/risk: parser and CLI tests assert that diagnostics point into the include file and stop processing cleanly. This is a direct fixture for `InvalidTranslationUnitException` paths.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-error2.c`
Purpose: second negative fixture. It references undeclared type `SS` and defines an enum.

Integration: validates that missing-type translation-unit failures are surfaced with file/line context. No recovery behavior is expected.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-include-order1.h`
Purpose: simple header defining `foo` as a typedef’d struct `foo_s`. It exists mainly to be included by a second header to test generation order.

Integration: order-sensitive dependency for CLI output stability tests.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-include-order2.h`
Purpose: include-order fixture that imports `test-include-order1.h` and declares `extern foo f;`. It tests whether generated code emits `struct_foo_s` before variable `f`.

Integration: specifically used by repeated CLI ordering tests to catch nondeterministic output.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-includes.h`
Purpose: inclusion fixture that directly includes `test-records.c` and adds `struct Name3` containing `struct Name *ptr;`. It checks whether indirect dependencies are retained or filtered depending on CLI include flags.

Risk/study note: including a `.c` file is intentional here to maximize visible declarations; it is a test artifact, not a style example.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-inttypes.cpp`
Purpose: tiny C++ fixture including `<inttypes.h>` and declaring nested typedef’d structs. It is used to ensure standard integer headers and typedef-containing records parse under C++ mode.

Integration: mostly a smoke fixture for include and typedef handling.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-library.c`
Purpose: single exported variable fixture (`int a = 0;`) accompanied by a comment showing `clang2py --preload` usage. It is the simplest file-backed translation test.

Integration: used by API tests for `translate_files()`.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-macros.h`
Purpose: macro-heavy fixture covering object-like macros, function-like macros, string concatenation, macro aliases, date macro expansion, and macros used inside declarations/initializers. It also defines char arrays and integer variables derived from macros.

Integration role: primary input for `MACRO_DEFINITION`, literal cleanup, string token merging, include filtering, and macro emission policy. Risks/study notes: it deliberately mixes supported and unsupported macro styles to expose boundary behavior.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-notebook-1.c`
Purpose: small variable-initializer fixture with scalar, string, and integer-array initializers. Not much structure, but it hits `VAR_DECL` and initializer extraction.

Study note: `int version = 2.0;` intentionally relies on C conversion rules, so generated Python should reflect the integer result after clang parsing.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-padding.c`
Purpose: padding/layout fixture for packed and unpacked structs, pointer-containing structs, nested records, and a typedef’d bitfield struct. It stresses synthesized `PADDING_n` fields and target-dependent alignment.

Integration: used heavily by `test_record.py` to compare exact padding offsets and sizes on x86 vs x86_64. It is the main fixture for `_make_padding()` behavior.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records-complex.c`
Purpose: complex anonymous record fixture with nested anonymous structs/unions, named anonymous fields, and packed inner anonymous structs. It defines `complex1` through `complex6` and pointer typedefs.

Integration: drives anonymous-name generation, nested record registration, `_anonymous_` exposure in generated ctypes, and packed-layout handling. Risk is high because these shapes depend on subtle name synthesis rules from `get_unique_name()`.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-records.c`
Purpose: broad record fixture covering packed/unpacked structs, self- and forward-referential pointers, arrays, enums, typedef’d records, bitfields, packed typedef’d structs, forward declarations, and a flexible-array-like field. It is the suite’s core structural dataset.

Integration: many tests use it for size, offset, include, ordering, and cross-arch checks. Study note: this file exercises nearly every major record and typedef path in both handlers.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-stdbool.c`
Purpose: fixture including `<stdbool.h>` and embedding `bool` fields in a typedef’d struct `foo`. It verifies standard boolean typedef resolution in C mode.

Integration: narrow coverage for standard-header scalar mapping.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-stdint.cpp`
Purpose: `<stdint.h>` include smoke test under C++ with simple typedef’d structs. It is used for standard integer type-size checks and include-path sensitivity.

Risk/study note: related tests show host toolchain/header availability can make this fixture fail in CI or cross-target scenarios.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-strings-8859-1.cpp`
Purpose: encoding edge-case fixture containing ISO-8859-1 bytes in a string literal. Comments document expected LLVM IR byte content.

Integration: used to probe non-UTF-8 literal handling, though tests mark Python 3 behavior as problematic. Risk is inherently environment/encoding sensitive.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-strings.cpp`
Purpose: comprehensive string-literal fixture for UTF-8, wide strings, hex escapes, C++11 `u8`/`u`/`U`/raw string prefixes, and encoding expectations documented via comments. It defines multiple global string pointers (`a` through `i`).

Integration role: directly targets `_clean_string_literal()` and string literal tokenization behavior. Risks are high across Python versions, wchar width, and libclang token exposure.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-zero-length-array.c`
Purpose: flexible-array/incomplete-array fixture. It defines `struct example` with trailing `details[]`, a typedef `array[]`, `struct blah` with `char varsize[]`, and `struct bar` with `char *varsize[]`.

Integration: used to validate incomplete-array representation and the record-layout fallback for clang’s `-2` field offsets. Study note: handler code explicitly special-cases these cases.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_api.py`
Purpose: high-level API tests for `ctypeslib.translate()` and `translate_files()`. It checks string/IO/file inputs, config defaults/filtering, and file output generation with target flags.

Important symbols: `ApiTest`, `ConfigTest`, `config.CodegenConfig`. Integration role: this is the public API smoke suite, validating that lower-level parser/generator pieces compose into a usable namespace.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_bitfield.py`
Purpose: targeted regression suite for bitfield layout on x86 and x86_64 using `test-bitfield.c`. It compares generated ctypes sizes and offsets against clang and includes a specific known-bad `char` bitfield case.

Integration: primary consumer of record-fixup behavior. Study note: the expected-failure/disabled comments align closely with hacks in `_fixup_record_bitfields_type()`.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_callbacks.py`
Purpose: end-to-end callback interop test using the compiled `test-callbacks.so`. It verifies direct C calls, global function-pointer variables, returned function pointers, typedef’d callbacks, and callback-bearing struct binding.

Integration: proves that parsed function-pointer types become usable runtime callables, not just printable metadata.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_clang2py.py`
Purpose: large CLI regression suite for `clang2py`. It covers stdout/file/stderr behavior, stdin input, missing arguments, multiple inputs, translation-unit errors, include policies, help/version/debug output, target flags, ordering stability, definition-location comments, and regex filtering.

Important integration points: exercises subprocess invocation through `test.util.run()`, module-level `clang2py.main()`, and emitted Python text rather than only executed namespaces. This is the best map of supported CLI surface in the subset.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_clangparser.py`
Purpose: direct parser-level tests for `clangparser.Clang_Parser`. It checks file parsing, string parsing, registry state, missing-file behavior, and translation-unit error exceptions.

Integration: isolates parser concerns from code generation. Study note: it asserts `InvalidTranslationUnitException` rather than generic libclang failures for bad source input.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_cpp.py`
Purpose: C++ feature tests around namespaces, class generation, and inheritance flattening. It verifies parsed classes are registered and that base-class fields appear on derived classes.

Integration/risk: confirms `NAMESPACE` handling suppresses “not handled” logs and that class layouts survive unhandled C++-specific child cursors like methods/access specifiers.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_cross_arch.py`
Purpose: focused tests for cross-architecture helper code generation. It checks whether emitted code includes `POINTER_T` abstractions only when target pointer size differs from host.

Integration: validates a codegen policy rather than parser semantics. Useful for understanding emitted header simplification rules.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_enum.py`
Purpose: detailed enum semantics suite. It covers named/anonymous/typedef’d enums, `-fshort-enums`, signedness inference, size selection across 8/16/32/64-bit ranges, and enum/struct ordering.

Integration: this file is the behavioral spec for enum codegen, especially around choosing the correct ctypes integer type. Risks are mostly in matching compiler ABI rules exactly.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_fast_clang.py`
Purpose: bulk size/offset comparison suite between clang and generated ctypes objects across targets. It checks basic typedefs, records, includes, and complex anonymous-record fixtures.

Integration: acts as broad ABI regression coverage. Study note: expected-failure comments show standard-header resolution remains environment-sensitive.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_function.py`
Purpose: function declaration tests, especially codegen choices around unresolved libraries versus preloaded DLLs. It verifies stub generation, loaded-symbol binding, multi-function output, and variadic declaration handling.

Integration: complements callback tests by focusing on textual/runtime representation of ordinary functions. Risks include stub generation quality and variadic support limits.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_macro.py`
Purpose: extensive macro regression suite covering integer and floating literals, suffix stripping, sign handling, concatenated strings, macro aliases, predefined macros, function-like macros, attribute macros, enum macros, stringizing, and many expected-failure edges. It is the functional spec for `MACRO_DEFINITION` and literal parsing.

Integration/risk: this is one of the most fragile areas because it depends on libclang tokenization, preprocessing records, and Python-side evaluation heuristics. Many tests explicitly document unsupported or partially supported cases such as token pasting and some predefined integer macros.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_pointer.py`
Purpose: pointer-size and pointer-type regression tests. It checks cross-target `sizeof` for typedef’d pointers, confirms same-arch output omits compatibility wrappers, and records an expected-failure for C++ member pointers.

Integration: narrow validation of `TypeHandler.POINTER()` and codegen pointer abstractions.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_record.py`
Purpose: detailed record ABI suite for sizes, padding fields, nested anonymous records, forward declarations, flexible arrays, incomplete structs, ordering, and anonymous unions. It combines file-based and inline-source fixtures across x86/x86_64.

Integration role: this is the closest thing to a full specification for record translation behavior and generated ctypes ergonomics (`_anonymous_`, synthetic field/type names). Risks concentrate around anonymous naming stability and flexible-array offsets.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_strings.py`
Purpose: string and character literal tests across C/C++, wchar, raw strings, Unicode, and encoding edge cases. It validates runtime namespace values rather than only emitted text.

Integration/risk: tightly coupled to `_clean_string_literal()` and host/runtime Unicode behavior; several tests are skipped or expected to fail on Python 3/wchar-specific paths.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_types_sizes.py`
Purpose: size/type identity tests for typedef chains, target-specific scalar widths, and double-underscore names. It also checks alias equivalence across nested typedefs and pointer typedef chains.

Integration: verifies registry/name normalization and generator consistency for type objects, not only values. Study note: double-underscore handling is explicitly important because Python name mangling can interfere.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_types_values.py`
Purpose: broad value-generation suite for variables, integers, unsigneds, floats, typedefs, arrays, incomplete arrays, empty structs, forward declarations, function pointers, arithmetic expressions, macros, and complex anonymous structures. It is the main regression set for `VAR_DECL` initializer extraction.

Integration/risk: this file exercises many low-level cursor and literal paths together, so failures here often indicate registry, expression parsing, or record-layout regressions rather than only value conversion bugs.

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/util.py`
Purpose: test harness shared by the whole suite. `ClangTest` wraps parser setup, optional macro/comment parsing, code generation into a `StringIO`, `exec()` into a namespace, and ABI comparisons via `assertSizes()` / `assertOffsets()`.

Important symbols: `_gen()`, `gen()`, `convert()`, `_get_target_with_struct_hack()`, `clang2py()`, and `run()`. Integration role: this module binds together `clangparser`, `codegenerator`, `config`, and `Library`; its size/offset assertions are the common oracle for ABI fidelity.

## `sources/lttng-ust/Makefile.am`
Purpose: top-level Automake file for the `lttng-ust` project. It sets `ACLOCAL_AMFLAGS`, enumerates major subdirectories (`include`, `src`, `tools`, `doc`, `tests`, `extras`), and declares distributed docs/licenses.

Integration: anchors the build tree and exposes a `check-loop` convenience target delegating into `tests`. Risk is low; this is straightforward build orchestration.

## `sources/lttng-ust/configure.ac`
Purpose: main Autoconf script for configuring `lttng-ust`. It defines project/library versions, probes compilers and language features, sets warning/optimization flags, checks headers/libraries/tools, configures optional features (NUMA, Java/JNI agents, Python agent, man pages, SystemTap), and emits a large set of `Makefile`s and generated headers.

Important configuration: version macros (`ust_version_*`, `ust_lib_version_*`, `ust_ctl_lib_version_*`), `AM_CFLAGS`/`AM_CXXFLAGS`/`AM_CPPFLAGS`, required dependencies (`liburcu >= 0.15`, pthreads, libdl), and feature conditionals such as `ENABLE_PYTHON_AGENT`, `ENABLE_NUMA`, `HAVE_CXX`. Integration role: this is the build/ABI control center for the native project; it governs generated config headers, SONAMEs, optional subsystems, and installation/report output.

Risks/study notes: feature availability depends heavily on host headers/tools and cross-compilation context; several paths hard-fail on missing prerequisites. The script also mixes modern checks with historical compatibility logic (Autoconf version branches, Python 3.12 setuptools handling), so changes here can have wide platform impact.

## `sources/lttng-ust/extras/Makefile.am`
Purpose: minimal Automake file for the `extras` subtree. It adds `$(srcdir)/abi` to `EXTRA_DIST` so ABI artifacts are recursively included in source distributions.

Integration: distribution packaging only; no build logic beyond shipping extra ABI data.
