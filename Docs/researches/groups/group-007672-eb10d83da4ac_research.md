## `sources/systemtap/translate.h`
Purpose: declares the translation pass entry points and the `unparser` interface that backend code generators implement to emit translated probe/module code.

Important symbols/configuration:
- `struct unparser` is the central abstraction for code emission. Its methods cover common header output, global declarations/initialization, module lifecycle hooks, function/probe emission, and identifier mangling.
- `emit_common_header()` documents the expected generated runtime scaffolding: constants like `MAXNESTING`, `MAXCONCURRENCY`, `MAXSTRINGLEN`, session-state enum/storage, and per-context state.
- `emit_global*()` and `emit_global_param()` separate declaration, initialization, and backend-specific parameter/setup paths.
- `emit_module_init()`, `emit_module_refresh()`, `emit_module_exit()`, plus kernel-specific init/exit hooks, suggest multiple runtime targets with different activation models.
- `c_localname`, `c_globalname`, `c_funcname` are mandatory name-mangling helpers for any external codegen user.
- `prepare_translate_pass(systemtap_session&)` runs pre-cache translation prep; comment says it can affect the hashed name.
- `translate_pass(systemtap_session&)` is the main translation stage entry.

Dependencies:
- Depends on AST/parser domain types from `staptree.h` and `parse.h` (`vardecl`, `functiondecl`, `derived_probe`, `systemtap_session`).
- Includes `translator-output.h`, so implementations are expected to emit through that formatting/output abstraction.

Integration role:
- This header is the contract between the parsed SystemTap script representation and concrete code-generation backends.
- Comments indicate it supports both kernel-module and dyninst-style targets, so callers likely choose a concrete `unparser` per backend.

Risks:
- Heavy reliance on comments for required output shape means interface misuse is easy if an implementation omits undocumented invariants.
- Pure virtual API is broad; backend drift or partial implementation could cause subtle translation differences.
- Name mangling is centralized by convention rather than type-safe wrappers, so bypassing these helpers risks symbol collisions in generated C/kernel code.

Study notes:
- Trace concrete subclasses of `unparser` to understand actual target backends and how lifecycle methods map to generated files.
- The split between `prepare_translate_pass` and `translate_pass` is important for cache key correctness.

## `sources/systemtap/translator-output.cxx`
Purpose: implements `translator_output`, a small pretty-printing/output context used by the translator when generating source files.

Important symbols/configuration:
- `translator_output(ostream&)` wraps an existing stream without owning it.
- `translator_output(const string&, size_t)` opens an owned `ofstream`, allocates a manual buffer, and applies it via `pubsetbuf`.
- `new_common_header(...)` replaces `hdr` with a new `translator_output`, implying a secondary generated header stream/file such as `stap_common.h`.
- `close()` only closes the owned file stream (`o2`).
- `newline(int indent)` adjusts `tablevel`, emits newline plus two-space indentation per level, and flushes/asserts on underflow.
- `indent(int indent)` changes indentation without emitting a newline.
- `line()` returns the raw stream for direct writes.

Dependencies:
- Implementation depends only on standard library stream/string facilities and its own header.
- Uses `assert`, so indentation underflow is a debug-time contract check.

Integration role:
- This is low-level infrastructure shared by translation code; it standardizes formatting and allows codegen to manage multiple output streams, including a companion header.
- `filename` and `trailer_p` are not used here, but the class layout suggests higher layers use them for link/order management of generated artifacts.

Risks:
- `hdr` is heap-managed and replaced with `delete hdr`, but the destructor does not delete `hdr`; ownership/lifetime likely lives elsewhere or leaks if not handled externally.
- `newline`/`indent` cast negative values through unsigned comparisons; the assert guards misuse, but the logic is subtle and worth checking in callers.
- No open/error-state validation for `ofstream`; failed file creation would propagate as bad stream state rather than explicit error handling.

Study notes:
- Inspect callers for how `hdr`, `trailer_p`, and `close()` are coordinated; this file alone does not establish full ownership semantics.
- The formatting policy is fixed at two spaces per indent level.

## `sources/systemtap/translator-output.h`
Purpose: declares the translator output helper used for structured source emission with indentation and optional separate header output.

Important symbols/configuration:
- Private state: `buf` for manual stream buffering, `o2` for optional owned file stream, `o` as the active output stream reference, and `tablevel` for indentation depth.
- Public metadata: `filename`, `trailer_p` (“linked before or after main generated source file”), and `hdr` for an associated common-header output context.
- `assert_0_indent()` intentionally does not assert zero indentation; comment explains pass-3 exceptions can bypass cleanup, and malformed generated C is acceptable because an earlier error should stop later compilation.
- `tellp()`/`seekp()` expose stream positioning, so callers may patch generated output in place.

Dependencies:
- Standard C++ I/O headers plus `cassert`.
- No project-specific types beyond integration via callers.

Integration role:
- Serves as the common emission surface used by translation backends instead of writing directly to streams/files.
- Stream-position APIs indicate some generators may reserve and later rewrite regions, which matters for binary/tooling-relevant output layout.

Risks:
- Raw-pointer ownership (`buf`, `o2`, `hdr`) makes lifetime discipline important.
- `seekp()` on arbitrary streams can fail silently depending on stream type/state.
- The relaxed `assert_0_indent()` policy favors error tolerance over invariant enforcement, which can hide formatting bugs until generated code compilation.

Study notes:
- Compare this header with codegen call sites to see whether `hdr` is always used as a sidecar header or sometimes omitted.
- The comment about pass-3 exceptions is a useful clue about translator phase structure and error recovery expectations.

## `sources/systemtap/version.h`
Purpose: defines how the build composes the extended SystemTap version string from git metadata and optional extra-version configuration.

Important symbols/configuration:
- `STAP_EXTENDED_VERSION` is a macro, not a function, and expands differently depending on `GIT_REPO`.
- In git builds: prefer `GIT_PRETTY_REV` unless `STAP_EXTRA_VERSION` is non-empty, in which case concatenate `GIT_MESSAGE ", " STAP_EXTRA_VERSION`.
- In non-git builds: prefer `STAP_EXTRA_VERSION` when present, otherwise `GIT_MESSAGE`.

Dependencies:
- Relies on preprocessor symbols/macros defined elsewhere: `GIT_REPO`, `STAP_EXTRA_VERSION`, `GIT_MESSAGE`, `GIT_PRETTY_REV`.
- This is build-configuration-sensitive rather than source-runtime logic.

Integration role:
- Centralizes version-string policy for binaries/tools that report SystemTap build identity.
- The distinction between git and non-git sources implies packaging/release builds inject different metadata.

Risks:
- Assumes `STAP_EXTRA_VERSION` is indexable as a string-like macro/expression (`[0]`), so build definitions must match that contract.
- Macro concatenation can be fragile if upstream definitions are not string literals or compatible expressions.

Study notes:
- To understand final version output, inspect the configure/build system definitions for the referenced macros; this header only encodes selection policy.

## `sources/systemtap/zanata.xml`
Purpose: localization service configuration for syncing SystemTap gettext translations with Zanata.

Important symbols/configuration:
- Service URL: `https://translate.zanata.org/zanata/`.
- Project identifiers: `project=systemtap`, `project-version=main`, `project-type=gettext`.
- Large `<locales>` list enumerates supported translation locales, including both regional and generic codes (`de-DE` and `de`, `zh-Hans-CN` and `zh-CN`, etc.).

Dependencies:
- Depends on Zanata’s config schema via the XML namespace `http://zanata.org/namespace/config/`.
- Operationally tied to gettext-based translation assets, though those files are not shown here.

Integration role:
- This is build/release tooling metadata rather than runtime code. It tells translation tooling which project/version/locales to synchronize.
- Relevant to source tree maintenance and packaging of localized messages.

Risks:
- Duplicate or overlapping locale codes may create ambiguity in translation workflows.
- `project-version` is pinned to `main`; release branch workflows may require separate handling elsewhere.
- The file reflects external service configuration; stale service URLs or unsupported locales would break localization automation.

Study notes:
- If researching i18n behavior, treat this as pipeline configuration only; it does not define runtime locale loading or message catalog mechanics.
