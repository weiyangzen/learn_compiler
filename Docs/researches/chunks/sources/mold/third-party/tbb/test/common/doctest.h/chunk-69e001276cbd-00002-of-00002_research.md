## `sources/mold/third-party/tbb/test/common/doctest.h`

Partial view of doctest’s implementation section, focused on reporters, command-line parsing, and test execution.

**Purpose:** Implements doctest runtime behavior: console/JUnit reporting, option parsing, context lifecycle, test discovery filtering, ordering, execution, query modes, and default `main()` when `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` is enabled.

**Important symbols/configuration:**
- `JUnitReporter`: emits JUnit XML via `XmlWriter`; records testcase timing, failures, errors, subcase names, and optional doctest version/timestamps.
- `ConsoleReporter`: default human-readable reporter; prints intro/help, registered reporters, test summaries, failures, messages, contexts, subcase stack, durations, and failure reason diagnostics.
- `DebugOutputWindowReporter`: Windows-only reporter forwarding console output to the debugger output window when a debugger is active.
- `DOCTEST_REGISTER_REPORTER("junit", 0, JUnitReporter)` and `"console"` register built-in reporters.
- `parseOptionImpl`, `parseOption`, `parseFlag`, `parseCommaSepArgs`, `parseIntOption`: command-line parsing helpers.
- `Context::parseArgs`: maps CLI filters/options into `ContextState`, including test filters, reporter selection, ordering, random seed, range execution, abort threshold, color/output flags, query flags, and timing/version controls.
- `Context::run`: central execution engine.
- `IReporter` interface helpers expose active/stringified `INFO()` contexts to reporters.
- Config macros affect behavior: `DOCTEST_PLATFORM_WINDOWS`, `DOCTEST_CONFIG_NO_UNPREFIXED_OPTIONS`, `DOCTEST_CONFIG_OPTIONS_PREFIX`, `DOCTEST_CONFIG_NO_EXCEPTIONS`, `DOCTEST_CONFIG_NO_INCLUDE_IOSTREAM`, `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN`, `DOCTEST_CONFIG_DISABLE`.

**Dependencies:** Uses C++ standard library streams, strings, vectors, sets, sorting, formatting, file streams, randomization via `std::rand`, and platform-specific Windows debug output hooks. It depends heavily on doctest internals visible by symbol only here: `ContextState`, `TestCase`, `TestCaseData`, `AssertData`, `MessageData`, `SubcaseSignature`, `FatalConditionHandler`, reporter registries, filter matching, comparators, timers, color handling, and exception translation.

**Integration role:** This file is a bundled single-header doctest implementation used by the TBB test subtree. It supplies both the test framework runtime and optional generated `main()`, so test binaries including it with implementation macros get command-line test selection, execution, and reporting without a separate library. Reporter registration lets test runs choose `console`, `junit`, listeners, or Windows debug output through CLI filters.

**Risks/notes:**
- `parseIntOption` explicitly notes a TODO: it uses `std::atoi`, relying on weak/ambiguous failed-parse behavior.
- Reporter objects are manually allocated and deleted in `Context::run`; cleanup is centralized in `cleanup_and_return`.
- If no requested reporter matches, there is only a TODO comment; behavior may be silent or incomplete depending on surrounding code.
- `rand` ordering uses `std::srand`/`std::rand`, so randomness is simple and global-state based.
- Output path handling opens `p->out` directly with `std::fstream::out`; failure handling is not visible in this chunk.
- Global state such as `g_cs`, `g_no_colors`, and `is_running_in_test` makes execution contextful and relevant for nested or concurrent use.
- Mutex locks protect reporter logging paths, but broader global framework state is still shared.
- Query modes reuse reporters through `report_query`; `count`, `list-test-cases`, `list-test-suites`, help/version/reporters all exit early.
- Subcases are executed by repeated test invocation until `nextSubcaseStack` is empty; reporters receive `test_case_reenter` between passes.

**Study notes:** Start from `Context::run` to understand runtime flow: set global context, configure output, choose reporters, handle query mode, collect/sort tests, apply filters/ranges, execute each selected test with subcase traversal, finalize stats, notify reporters, clean up. Then study `ConsoleReporter` for the visible user-facing semantics and `JUnitReporter` for CI/XML integration behavior.
