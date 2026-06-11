# Research: sources/bpftrace/tests/type_checker.cpp

Source group: `group-004702-6ce0c71dba9a`
Grouped report: `Docs/researches/groups/group-004702-6ce0c71dba9a_research.md`

## `sources/bpftrace/tests/type_checker.cpp`

- **Purpose:** Massive semantic regression suite for bpftrace’s frontend type checker. It does more than “type checking” narrowly: the harness runs parse/import/control-flow/attachpoint/clang/builtin/macro/type-resolution passes, then asserts on diagnostics, rewritten AST shape, and inferred `TypeMap` results.

- **Important symbols/configuration:**
  - `TestResult`: returns both moved `ast::ASTContext` and resolved `ast::TypeMap`, so tests can inspect final AST nodes and inferred types.
  - Argument tag structs `Mock`, `UnsafeMode`, `NoFeatures`, `Warning`, `NoWarning`, `Error`, `Types`, `ExpectedAST`: lightweight ad-hoc DSL for configuring a test case.
  - `extract<T>()`: variadic helper enforcing at most one argument of each tag type at compile time.
  - `clean_prefix()`: normalizes raw string literals used for multiline diagnostics by trimming leading newlines.
  - `TypeCheckerHarness::test(...)`: core fixture method. It resets mocked runtime state, builds a fresh `ASTContext`, injects mock `BPFtrace`, optional `TypeMetadata`, and runs a fixed `PassManager` pipeline ending at `CreateTypeResolverPass()`. It then checks warnings/errors/AST matcher expectations and returns resolved types if analysis succeeded.
  - `TypeCheckerTest` and `TypeCheckerBTFTest`: split generic semantic tests from BTF-backed probe/args behavior; the latter inherits `test_btf`.

- **Dependencies visible in this file:**
  - GoogleTest/GoogleMock for assertions and matchers.
  - Frontend passes from `ast/passes/*`, especially import, macro, attachpoint, builtin, clang parse, map sugar, named params, and type resolver.
  - `ast_matchers.h` plus helpers like `Program()`, `Probe()`, `AssignMapStatement()`, `Tuple()`, `Record()` to assert AST rewrites, not just diagnostics.
  - Mock infrastructure from `mocks.h`/`get_mock_bpftrace()` and `get_mock_function_info()`.
  - BTF/type-system APIs (`btf::Function`, `btf::FunctionProto`, `btf::Integer`, `btf::Pointer`, `ast::TypeMetadata`) to synthesize external helper signatures such as `__delete`, `__lookup_elem`, `__signal_process`, `__override`, and user-defined externs.

- **Integration role:**
  - This file is effectively the contract test suite for the semantic analyzer/type system layer. It validates:
    - builtin variables/functions and probe-specific availability,
    - map key/value consistency and scalar vs keyed map rules,
    - aggregation semantics (`count`, `sum`, `hist`, `stats`, etc.),
    - implicit/explicit integer widening/sign behavior,
    - tuples, records, arrays, strings, pointer arithmetic, dereference, field access,
    - control-flow constructs (`if`, `while`, `for` over maps and ranges, `unroll`, `return`),
    - macros/comptime/`typeof`/typed declarations,
    - subprogram signatures and returns,
    - BTF-backed probes (`fentry`, `fexit`, `rawtracepoint`, `kfunc`) and `args`/`retval`,
    - diagnostics text and sometimes exact AST normalization/cast insertion.
  - Because it drives the full pass chain, it also guards pass ordering assumptions and interactions, not only isolated type rules.

- **ABI/binary-tooling-relevant coverage visible here:**
  - Explicit synthetic BTF function prototypes are created to model runtime helpers and externs.
  - Tests exercise C type parsing, struct/union layout-sensitive features (`offsetof`, field access, arrays, pointer depth), stack type encodings, kernel/user pointer helpers, BTF type tags, and probe-context/`ctx` typing.
  - BTF-backed fixtures validate function argument/return typing for traced kernel symbols and raw tracepoints.

- **Risks / maintenance concerns:**
  - Very large monolithic file; high cognitive load and likely slow compile/test iteration.
  - Many tests assert exact diagnostic substrings and sometimes full AST rewrites, so innocuous wording/location changes can break them.
  - Repeated inline BTF/external-function setup suggests duplication and fixture drift risk.
  - Comments like `// Error location is incorrect: #3063` document known instability; this suite knowingly locks in some imperfect behavior.
  - The harness assumes a specific pass order; adding/reordering passes could invalidate many expectations at once.
  - Some semantics depend on architecture (`arch::Host::Machine`) and feature flags (`NoFeatures`, safe mode), so portability/regression debugging may be subtle.

- **Study notes:**
  - Start with `TypeCheckerHarness::test()`; it defines the semantic pipeline and all configurable knobs.
  - Then scan AST-expectation-heavy tests (`map_aggregations_implicit_cast`, mixed integer/tuple/record tests, loop-context tests) to see what transformations the type pass inserts.
  - The manually constructed `TypeMetadata` blocks show how runtime helpers are surfaced to the analyzer.
  - `TypeCheckerBTFTest` is the best entry point for understanding BTF-dependent probe semantics and `args` typing.
  - This file is valuable as executable language spec: the test names and expected diagnostics collectively define supported bpftrace language behavior.
