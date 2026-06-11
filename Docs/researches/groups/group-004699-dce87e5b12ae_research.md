## `sources/bpftrace/tests/ast_matchers.h`
- Purpose: header-only matcher DSL for AST-focused tests, layering GoogleTest/GoogleMock matchers over `ast::*` nodes, `ASTContext`, and parser/type helper structs.
- Key symbols: generic `PredicateMatcher`, `NodeMatcher`, `MatchWith`, `CheckField`, `CheckList`, plus a large catalog of concrete builders like `Program()`, `Probe()`, `Binop()`, `Typeof()`, `VarDeclStatement()`. It depends on node APIs such as `addError()`, variant-style `Expression`/`Statement` wrappers, and `ASTContext::diagnostics()`.
- Integration/risk/study notes: this is core test infrastructure for pass tests like literal folding and AST validation; failures are designed to annotate the real AST node’s diagnostics. Heavy template/requires usage means matcher breakage will track AST field renames or wrapper-type changes quickly, but compile errors can be noisy.

## `sources/bpftrace/tests/async_action.cpp`
- Purpose: unit-tests async userspace handlers for deferred actions such as `join`, `time`, `runtime_error`, `syscall`, `cat`, `printf`, and non-map printing.
- Key symbols: `AsyncActionTest` fixture wires `MockBPFtrace`, `output::TextOutput`, and `AsyncHandlers`; helper templates `build_each_field`, `build_fields`, and `handler_proxy` synthesize `Field` metadata and packed `OpaqueValue` payloads that mirror runtime async-event encoding.
- Integration/risk/study notes: this sits at the boundary between BPF-side event layout and userspace formatting/execution. Important risks covered are safe-mode rejection, `strftime` failure handling, helper-runtime warning text, and format-string argument packing; the field builder only supports strings and integral types, so test coverage is intentionally narrow.

## `sources/bpftrace/tests/attached_probe.cpp`
- Purpose: minimal regression test for `AttachedProbe::make()` rejecting an invalid kprobe definition.
- Key symbols: constructs `Probe` with `ProbeType::kprobe`, empty `attach_point`, and zero `address`, then expects `AttachedProbe::make()` to fail.
- Integration/risk/study notes: validates attach-time input sanity before kernel interaction. Coverage is intentionally tiny; if probe validation rules expand, this file will not catch much beyond the empty-name/zero-address case.

## `sources/bpftrace/tests/attachpoint_passes.cpp`
- Purpose: exercises both attachpoint parsing and semantic checking passes across many probe syntaxes.
- Key symbols: helper `test()` pipelines `CreateParsePass()`, `CreateParseAttachpointsPass()`, and sometimes `CreateCheckAttachpointsPass()` through `ast::PassManager`; fixtures gate DWARF-specific source-location uprobe tests and architecture-specific watchpoint cases.
- Integration/risk/study notes: this is a high-value grammar/validation suite covering iter probes, uprobe language tags, DWARF `@file:line[:col]` forms, unsafe kprobe-by-address, probe aliases, benchmark/self/rawtracepoint/watchpoint/profile/interval/hardware/software rules. Risks are environment-sensitive behavior behind `HAVE_LIBDW`, host arch checks, and mock assumptions about function/module catalogs.

## `sources/bpftrace/tests/bitfield.cpp`
- Purpose: verifies `Bitfield::to_opaque()` extraction logic from packed `OpaqueValue` inputs.
- Key symbols: uses `Bitfield{ read_bytes, access_rshift, mask }` over `uint8_t`/`uint16_t`/`uint32_t`/`uint64_t` payloads, including a boundary-crossing case.
- Integration/risk/study notes: directly protects ABI-relevant field decoding used by struct field access. Coverage is small but focused on mask/shift correctness; endianness nuances are not explored here.

## `sources/bpftrace/tests/bpfbytecode.cpp`
- Purpose: compile a simple program through parsing, Clang, type resolution, and LLVM/codegen passes, then inspect emitted `BpfBytecode`.
- Key symbols: `codegen()` runs `AllParsePasses`, LLVM init, Clang build, type system/resolver, and `AllCompilePasses`; `create_programs` inspects `bpf_program__name()` and section name.
- Integration/risk/study notes: this is a thin end-to-end codegen smoke test ensuring probe/program naming conventions stay stable for libbpf integration. It does not inspect instruction content, relocations, or multi-probe behavior.

## `sources/bpftrace/tests/bpftrace.cpp`
- Purpose: broad integration tests for `BPFtrace` probe registration, timestamp handling, module discovery, key sorting, and map formatting.
- Key symbols: `parse_probe()` builds a long pass pipeline from parse through compile; helper checkers validate `Probe` fields for kprobe/uprobe/usdt/tracepoint/profile/etc.; later tests cover `sort_by_key`, `resolve_timestamp`, `list_modules`, and `format()`/`output.map()` for scalar, aggregate, histogram, and tseries maps.
- Integration/risk/study notes: this file touches many runtime seams: probe expansion, naming, BTF-backed probe forms, map aggregation semantics, stable sort behavior, and text output conventions. Because many expectations are exact strings, small formatting changes or mock map-layout assumptions will break tests aggressively.

## `sources/bpftrace/tests/btf.cpp`
- Purpose: validates the internal BTF type model and helper constructors independent of the larger compiler pipeline.
- Key symbols: `btf::Types`, `AnyType`, and constructors/lookups for `Integer`, `Pointer`, `Array`, `Struct`, `Union`, `Enum`, `Enum64`, `Typedef`, qualifiers, `FunctionProto`, `Function`, `Var`; helper APIs `createTuple`, `createMap`, `getMapInfo`.
- Integration/risk/study notes: this is foundational for type import and pretty-print behavior, including parsing embedded test BTF data. The tests focus on metadata surfaces, not verifier/kernel compatibility; iteration and lookup semantics are pinned fairly tightly.

## `sources/bpftrace/tests/btf_common.h`
- Purpose: shared test fixtures that materialize embedded BTF bytes into a temporary file and point `BPFTRACE_BTF` at it.
- Key symbols: `test_btf` and `test_bad_btf` use `TempFile::create()`, `write_all()`, `setenv()`, and `unsetenv()`.
- Integration/risk/study notes: enables environment-driven BTF loading paths in tests without external files. Risk is process-global env mutation; tests assume clean setup/teardown ordering.

## `sources/bpftrace/tests/builtins.cpp`
- Purpose: semantic tests for builtin restrictions enforced by `CreateBuiltinsPass()`.
- Key symbols: helper `test()` injects `MockBPFfeature` and runs parse + attachpoint parse + builtins pass; cases cover `ctx`, `args`, `__builtin_retval`, `argN`, and `__builtin_func`.
- Integration/risk/study notes: this encodes the probe-type matrix for builtin legality and a feature-gated kernel helper check for `__builtin_func`. Risks are diagnostic-string churn and one likely namespace typo (`buitins`) that is harmless but notable.

## `sources/bpftrace/tests/child.cpp`
- Purpose: tests `util::ChildProc`/`create_child()` process lifecycle behavior.
- Key symbols: fixture resolves helper binaries (`true`, `false`, `wait10`); tests cover spawn failures, success/error exits, termination, destructor cleanup, pre-exec signal handling, STOP/CONT handling, ptrace-start mode, and PATH ambiguity with symlinks.
- Integration/risk/study notes: this is OS-facing runtime coverage for subprocess management used by tooling/runtime helpers. It depends on `/proc/self/exe`, signals, `waitpid`, filesystem semantics, and temp PATH mutation, so failures can be platform-sensitive.

## `sources/bpftrace/tests/clang_parser.cpp`
- Purpose: validates Clang-backed parsing of C definitions into bpftrace struct/type metadata and C-definition tables.
- Key symbols: `parse()` runs parse, attachpoint parse, args resolver, field analyser, and Clang parse; tests inspect `bpftrace.structs` and returned `ast::CDefinitions` for structs, unions, enums, typedefs, pointers, arrays, anonymous/nested records, bitfields, attributes, macros, BTF fallback/override, and builtin headers.
- Integration/risk/study notes: this is a major ABI-relevant suite because field offsets, sizes, array/string coercions, and bitfield masks must match Clang/BTF/DWARF expectations. Many assertions are layout-sensitive and some are endianness-conditional; BTF override behavior is intentionally strict and easy to regress.

## `sources/bpftrace/tests/codegen-tests.sh`
- Purpose: deprecated stub script.
- Key symbols: just prints that codegen tests no longer exist.
- Integration/risk/study notes: build/test harnesses may still reference this path; behavior is intentionally inert.

## `sources/bpftrace/tests/collect_nodes.cpp`
- Purpose: unit-tests the `CollectNodes<T>` AST visitor utility.
- Key symbols: synthetic AST built with `ASTContext::make_node`, then `CollectNodes<Variable>` or `CollectNodes<Binop>` traverses direct, indirect, nested, filtered, and repeated visits.
- Integration/risk/study notes: confirms traversal order and predicate filtering over AST ownership/wrapper machinery. It is a small utility test with little external dependency beyond visitor semantics.

## `sources/bpftrace/tests/config.cpp`
- Purpose: validates runtime `Config` key parsing and normalization outside the AST config block.
- Key symbols: `Config::set()` exercised for booleans, integers, strings, enums, case-insensitive/prefix-insensitive key lookup, and error reporting for unknown or env-only keys.
- Integration/risk/study notes: protects CLI/env/config plumbing behavior and default assumptions like `print_maps_on_exit == true`. Errors are string-matched, so diagnostic wording is part of the contract here.

## `sources/bpftrace/tests/config_analyser.cpp`
- Purpose: tests the AST config pass that parses `config = { ... }` blocks and writes into `BPFtrace::config_`.
- Key symbols: pass pipeline is parse + `CreateConfigPass()`; helpers validate diagnostics, warnings, and side effects on live config fields like `max_map_keys`, `stack_mode`, `user_symbol_cache_type`, and `log_size`.
- Integration/risk/study notes: bridges source-level config statements to runtime config mutation. Important risk areas are env-only keys, type mismatches, deprecated settings, and exact diagnostic spans.

## `sources/bpftrace/tests/control_flow_analyser.cpp`
- Purpose: smoke-tests control-flow analysis on subprogram returns.
- Key symbols: runs `AllParsePasses()` with mock type metadata/function info; cases cover simple returns, nested `if/else`, and `void` functions.
- Integration/risk/study notes: coverage is minimal and currently positive-path only. It establishes that parse-pass bundles include control-flow validation for subprograms, but it does not probe missing-return failures or loop-heavy paths.

## `sources/bpftrace/tests/data/CMakeLists.txt`
- Purpose: builds and embeds test fixture binaries/data for BTF and DWARF-driven tests.
- Key symbols: custom `bpf()` macro produces `data_source.btf`, function metadata, and `data_source_exe`; `embed()` converts BTF and executable bytes into headers; separate `data_source_cxx` executable is built with debug info for C++ field-analysis tests.
- Integration/risk/study notes: this is build-system glue for binary/tooling-relevant fixtures. The comment notes BTF lacks C++ support, which explains why C++ coverage uses executable debug info rather than embedded BTF.

## `sources/bpftrace/tests/data/data_source.c`
- Purpose: canonical C fixture defining types, functions, iter structs, raw tracepoint stub, kfunc-like symbols, arrays, anon structs/unions, bitfields, and percpu globals used by BTF/DWARF/field-analysis tests.
- Key symbols: `Foo1`-`Foo4`, `Arrays`, `ArrayWithCompoundData`, `anon_structs`, iter wrapper structs, `func_1/2/3`, `func_arrays`, `func_anon_struct`, `bpf_iter_task*`, `bpf_map_sum_elem_count`, `__probestub_event_rt`, `tcp_shutdown`, `process_counts`.
- Integration/risk/study notes: this file is effectively an ABI fixture; layout, names, debug info, and symbol reachability are the test contract. `main()` intentionally references symbols so the compiler does not optimize them away.

## `sources/bpftrace/tests/data/data_source_cxx.cpp`
- Purpose: C++ fixture for inheritance/layout/debug-info tests that cannot use BTF.
- Key symbols: class hierarchy `Parent`/`Child`/`GrandChild`, diamond-ish `Top`/`Left`/`Right`/`Bottom`, mixed-base `Multi`, and functions `func_1/2/3` using `dynamic_cast` and references.
- Integration/risk/study notes: designed to expose base-class fields, shadowing, multiple inheritance, and reference members in DWARF/field analysis. Layout/debug info can vary more across compilers than the C fixture.

## `sources/bpftrace/tests/deprecated.cpp`
- Purpose: verifies deprecated-syntax diagnostics from `CreateDeprecatedPass()`.
- Key symbols: single regression for `sarg0`, expecting deletion guidance mentioning version history.
- Integration/risk/study notes: tiny but user-facing; diagnostic wording is part of the compatibility message contract.

## `sources/bpftrace/tests/diagnostic.cpp`
- Purpose: tests diagnostic emission behavior under warning log suppression.
- Key symbols: `ast::Diagnostics`, `addWarning()`, `addError()`, hint emission, and log macros `DISABLE_LOG(WARNING)` / `ENABLE_LOG(WARNING)`.
- Integration/risk/study notes: ensures warning silencing does not hide errors or error hints. This couples diagnostics to the logging subsystem rather than purely AST internals.

## `sources/bpftrace/tests/dwarf_common.h`
- Purpose: shared fixture that writes embedded DWARF test executable bytes to a temp file and makes it executable.
- Key symbols: `test_dwarf` owns `TempFile`, stores `path`, exposes `bin_`, and calls `chmod(0755)`.
- Integration/risk/study notes: supports real-user-info / DWARF attachpoint and field-analysis tests without external binaries. Like `btf_common.h`, it relies on temp-file lifecycle and process-local filesystem state.

## `sources/bpftrace/tests/field_analyser.cpp`
- Purpose: validates field/type discovery pass behavior using mock BTF data and optional real DWARF user info.
- Key symbols: pass pipeline runs parse, attachpoint parse, probe/AP expansion, args resolver, and `CreateFieldAnalyserPass()`; tests inspect imported structs, arrays, anon structs, bitfields, pointer dereference behavior, and struct casts from BTF and DWARF.
- Integration/risk/study notes: this is another ABI-heavy suite, especially for offsets, array flattening, anonymous record naming, and bitfield extraction. Important known limitation is disabled multidimensional-array precision under BTF flattening.

## `sources/bpftrace/tests/fold_literals.cpp`
- Purpose: detailed AST-level tests for `CreateFoldLiteralsPass()` constant folding and compile-time conditional reduction.
- Key symbols: helper `test()` wraps source into a `begin` probe, runs `AllParsePasses()` + fold pass, then validates transformed AST with the matcher DSL from `ast_matchers.h`; cases cover arithmetic, comparison, bitwise/logical ops, string slicing, tuple/array access, ternary, unary, `comptime`, and block collapse.
- Integration/risk/study notes: this is a dense semantic contract for compile-time evaluation, overflow/underflow diagnostics, and cases intentionally left unfused. Because it asserts concrete AST shapes, it is sensitive to even benign optimizer/refactoring changes in expression normalization.
