## `sources/mold/third-party/tbb/test/common/doctest.h`

This chunk is the first half of an auto-generated single-header copy of doctest 2.4.11, modified by Intel for oneTBB tests. It provides both the public doctest API and, when `DOCTEST_CONFIG_IMPLEMENT` is defined, much of the implementation. It is test infrastructure, not mold linker logic.

Important configuration is macro-driven. The header detects compiler/version/platform via `DOCTEST_MSVC`, `DOCTEST_CLANG`, `DOCTEST_GCC`, `DOCTEST_ICC`, `DOCTEST_PLATFORM_*`, and toggles behavior for exceptions, POSIX signals, Windows SEH, multithreading, DLL export/import, colored output, and disabled tests. `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` implies `DOCTEST_CONFIG_IMPLEMENT`; `DOCTEST_CONFIG_DISABLE` turns registration/assertion macros into mostly empty or evaluation-only forms. ABI-facing knobs include `DOCTEST_INTERFACE`, `DOCTEST_SYMBOL_EXPORT`, `DOCTEST_SYMBOL_IMPORT`, `DOCTEST_INTERFACE_DECL`, and `DOCTEST_INTERFACE_DEF`.

Core public symbols include `doctest::String`, `Contains`, `Approx`, `IsNaN`, `Context`, `IReporter`, `IContextScope`, `TestCaseData`, `AssertData`, `MessageData`, `ContextOptions`, and result/stat structs such as `TestRunStats` and `CurrentTestCaseStats`. `String` is a custom small-string implementation with a 24-byte inline buffer and heap fallback; many doctest internals use it to avoid depending heavily on `std::string` in the forward-facing API.

The macro surface is extensive: `TEST_CASE`, `SUBCASE`, `TEST_SUITE`, `CHECK`, `REQUIRE`, `WARN`, binary comparison variants, exception assertions, BDD aliases, reporter/listener registration, exception translator registration, and message/context helpers. Registration works through static initialization helpers such as `DOCTEST_REGISTER_FUNCTION`, `regTest`, and `setTestSuite`, using anonymous names generated with `__COUNTER__` or `__LINE__`.

The implementation portion visible here defines string storage, assertion decomposition, context scope logging, exception translation, subcase traversal, test registration, timing, crash/signal handling, reporter registration, XML writing, XML reporter behavior, and the beginning of a JUnit reporter. Runtime state is centralized in `detail::ContextState`, with global pointer `g_cs`; test counters may use `MultiLaneAtomic` unless disabled. There is a TBB-specific MSVC workaround in `doctest_thread_local_wrapper` to avoid constructing/destructing unused thread-local objects during process/runtime teardown.

Dependencies are mostly standard C/C++ headers: streams, containers, atomics, mutexes, strings, time, math, signals, filesystem-ish POSIX calls, and platform APIs. Windows paths include `windows.h`, SEH, console colors, CRT report handling, and debugger detection. POSIX paths include `unistd.h`, `sys/time.h`, `sigaction`, `sigaltstack`, and `/proc/self/status` for debugger detection on Linux. XML writer code is copied from Catch2.

Integration role: this header is the testing framework used by TBB tests inside the vendored mold tree. Test translation units include it and use macros to register tests at static initialization time. A single translation unit likely defines `DOCTEST_CONFIG_IMPLEMENT` or `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` to emit the implementation.

Risks and sharp edges:
- Static initialization is central to test registration; ordering and duplicate test names can matter.
- `String::substr` computes `size() - 1 - pos`, so callers must avoid invalid `pos`.
- Global `g_cs` must be initialized by `Context` before assertions outside normal test execution; otherwise paths using `getContextOptions()`/reporters can be fragile.
- Signal/SEH handlers alter process-global handlers during test execution.
- XML output performs escaping and UTF-8 validation but only checks encoding form, not all XML scalar validity.
- Macro-heavy assertion decomposition can produce surprising compile errors for complex expressions, especially with overloaded operators.

Study notes: treat this file as vendored/generated infrastructure. Prefer changing test code or doctest configuration macros rather than editing this header. When debugging tests, follow the path from `TEST_CASE` registration to `detail::getRegisteredTests()`, then `Context::run()` in the implementation portion. For assertion behavior, focus on `ResultBuilder`, `ExpressionDecomposer`, `AssertData`, and the `DOCTEST_ASSERT_*` macros.
