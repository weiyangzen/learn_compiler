## `sources/llvm-project/clang/test/CodeGen/attr-disable-tail-calls.c`
Purpose: checks how `disable_tail_calls` reaches LLVM IR, and how the global driver flag `-fno-optimize-sibling-calls` affects ordinary functions. Key symbols are `f1`, `f2`, and the `DISABLE`/`ENABLE` `FileCheck` prefixes that compare attribute groups for `"disable-tail-calls"="true"` vs omission of `"false"`. Integration is direct `clang_cc1 -emit-llvm` IRGen testing on macOS x86_64; risk is brittle dependence on attribute emission policy, especially the expectation that `"false"` is not materialized.

## `sources/llvm-project/clang/test/CodeGen/attr-error.c`
Purpose: verifies the `error("...")` function attribute lowers to LLVM’s `"dontcall-error"` function attribute and that call sites carry `!srcloc`. Important symbols are `foo`, `bar`, `[[ATTR]]`, and `[[SRCLOC]]`. Integration is with diagnostic-oriented IR metadata rather than frontend diagnostics; study note is to compare this with the analogous warning test to see the shared lowering shape.

## `sources/llvm-project/clang/test/CodeGen/attr-func-def.c`
Purpose: checks that definition-time attributes override or coexist correctly under optimization, specifically `__attribute__((optnone))` on `foo1` while the TU is compiled with `-Oz`. `foo2` should keep `optsize`, while `foo1` gets `optnone`; that split is the core configuration. Integration role is a regression guard around function-definition attribute propagation; risk is any change in the rule ordering between `-Oz` defaults and explicit `optnone`.

## `sources/llvm-project/clang/test/CodeGen/attr-function-return.c`
Purpose: exercises the C spelling of `function_return` under many global `-mfunction-return=` modes and synthetic-function producers like gcov, ASan, and TSan. Key symbols are the many `keep`/`thunk-extern` functions, redeclaration cases like `change_def*`, and checks for `fn_ret_thunk_extern` in attribute groups. Integration role is broad coverage of attribute precedence, redeclaration merging, and default policy inheritance; risks are high because it depends on exact IR attribute presence across instrumentation-generated functions.

## `sources/llvm-project/clang/test/CodeGen/attr-function-return.cpp`
Purpose: verifies the same `function_return` lowering in C++ contexts: lambdas, member functions, and `extern "C"` declarations. Key symbols are `foo`, `bar`, `baz`, `Foo::foo`, `extern_c`, and the mangled lambda/member names matched by `FileCheck`. Integration is specifically about C++ entity kinds and mangling boundaries; study note is that unattributed lambdas should only inherit the global mode, while explicitly attributed ones override it.

## `sources/llvm-project/clang/test/CodeGen/attr-ifunc.c`
Purpose: negative and platform-conditional validation for `ifunc`, including unsupported targets, alias cycles, wrong resolver types, self-definition conflicts, and Darwin mangled-name handling. Important symbols are `CHECK_ALIASES`, the resolver functions `f*_ifunc`, and expected diagnostics on Windows, Darwin, Linux, AArch64, and AIX. Integration role is semantic validation before IR emission; risk is target-specific wording and name-mangling sensitivity.

## `sources/llvm-project/clang/test/CodeGen/attr-ifunc.cpp`
Purpose: C++-specific `ifunc` diagnostics, especially that resolver references must use mangled names and that fix-it hints suggest those names. Symbols `f1_ifunc`, `f6_resolver_resolver`, `f6_resolver`, and `func` are paired with `CHECK` lines validating parseable fix-its. Integration is with Clang diagnostics rather than IR structure; study note is that the test is mostly about frontend symbol resolution in the presence of C++ mangling.

## `sources/llvm-project/clang/test/CodeGen/attr-leaf.c`
Purpose: checks that `__attribute__((leaf))` lowers to the LLVM `nocallback` attribute. The only symbol is `f`, compiled at `-Oz` to ensure normal optimization context. Integration role is a minimal regression test for attribute mapping; risk is small but tied to LLVM attribute spelling changes.

## `sources/llvm-project/clang/test/CodeGen/attr-loader-uninitialized.c`
Purpose: verifies `loader_uninitialized` produces `undef` globals instead of zero-initialized storage, including tentative definitions, arrays, structs, non-default address spaces, and `__private_extern__`. Key symbols are `tentative_attr_first/second`, `array`, `i`, `j1..j99`, and `private_extern_ok`. Integration is ABI-relevant global lowering; study note is that address-space preservation matters as much as the `undef` initializer.

## `sources/llvm-project/clang/test/CodeGen/attr-malloc.c`
Purpose: distinguishes plain `malloc` from deallocator-annotated `malloc(...)` forms in IR. `MallocFunc` should get `noalias`, while `MallocFunc2` and `MallocFunc3` intentionally should not. Integration role is guarding semantics around allocation contracts and alias analysis; risk is a future policy change on whether deallocator-annotated forms also imply `noalias`.

## `sources/llvm-project/clang/test/CodeGen/attr-maybeundef-template.cpp`
Purpose: checks template instantiation of `maybe_undef` and the insertion of LLVM `freeze` before passing potentially undefined values. Key symbols are template `test4<T>` and `test()`, with explicit instantiations for `float` and `int`. Integration is between semantic attribute handling and UB-safe IR generation; study note is that `freeze` appears at call sites, not in the callee ABI.

## `sources/llvm-project/clang/test/CodeGen/attr-maybeundef.c`
Purpose: broad C coverage for `maybe_undef`, including ordinary calls, variadics, redeclarations, and definitions whose attribute placement changes across declaration/definition boundaries. Important symbols are `t1/t2`, `VariadicFunction`, `func/func1`, and `foo/bar`, with checks focused on inserted `freeze` nodes only where needed. Integration role is call-lowering correctness for undefined-value tolerance; risk is brittleness in exact temporary numbering and some suspiciously dense `FileCheck` patterns around variadics.

## `sources/llvm-project/clang/test/CodeGen/attr-minsize.cpp`
Purpose: verifies `minsize` behavior from two sources: explicit `__attribute__((minsize))` and global `-Oz`, including propagation through template instantiation. Key symbols are `test1`..`test5` and attribute aliases `[[MINSIZE]]`/`[[MS]]`. Integration is attribute merging with optimization level defaults; study note is that under non-`Oz` modes only explicitly attributed functions should carry `minsize`.

## `sources/llvm-project/clang/test/CodeGen/attr-mode-enums.c`
Purpose: tests that `mode(...)` on enums changes the integer storage type correctly and can complete forward-declared enum types. Symbols `x1`..`x8`, typedefs `T3`..`T6`, and modes `QI/HI/SI/DI/TI` drive the checks. Integration is front-end type formation feeding IR layout; risk is ABI sensitivity because enum width directly affects storage and arithmetic.

## `sources/llvm-project/clang/test/CodeGen/attr-mode-vector-types.c`
Purpose: validates interaction between scalar `mode(...)` and `vector_size(...)`, checking both IR vector element types and `sizeof`. Important typedefs are `vec_t1`..`vec_t6`, spanning integer and floating modes. Integration role is type lowering for unusual vector definitions; study note is that the mode sets lane element type, while `vector_size` fixes total width.

## `sources/llvm-project/clang/test/CodeGen/attr-modular-format.c`
Purpose: checks lowering of `modular_format` into a compact `"modular-format"` IR attribute string, including duplication and argument-order normalization. Key symbols are `printf`, `myprintf`, `redecl`, `order1/2`, and `duplicate_identical`. Integration is attribute encoding for format-aware tooling; risk is any change in serialization order since the test matches the exact comma-joined payload.

## `sources/llvm-project/clang/test/CodeGen/attr-mprefer-vector-width.c`
Purpose: ensures `-mprefer-vector-width=` becomes an IR function attribute when meaningful, and is omitted for `none`. The only code symbol is `baz`; the real subject is the command-line configuration with `128`, `256`, and `none`. Integration is command-line to IR attribute plumbing; low complexity, but exact omission rules are the regression target.

## `sources/llvm-project/clang/test/CodeGen/attr-mrecip.c`
Purpose: verifies that `-mrecip=!sqrtf,vec-divf:3,divh` is serialized into the `"reciprocal-estimates"` function attribute. `baz` is just the anchor function. Integration role is driver/IRGen propagation of floating-point approximation policy; risk is mostly string-format churn.

## `sources/llvm-project/clang/test/CodeGen/attr-ms-forceinline.cpp`
Purpose: tests MSVC-style `[[msvc::forceinline]]` and `[[msvc::forceinline_calls]]` in both MSVC and non-MSVC triples with `-fms-extensions`. Key symbols are `foo`, the lambda in `call_lambda`, `bar`, and `call_bar`, with checks on both function attributes and call-site `alwaysinline`. Integration is attribute spelling compatibility and call-site lowering; study note is that `forceinline_calls` affects the call instruction, not the callee definition.

## `sources/llvm-project/clang/test/CodeGen/attr-msp430.c`
Purpose: checks MSP430 interrupt lowering: special calling convention, retention via `llvm.compiler.used`, `noinline`, and `"interrupt"="1"`. The only symbol is `foo` built for `msp430-unknown-unknown`. Integration is ABI-specific function emission; risk is target backend contract changes around interrupt CC or used-list handling.

## `sources/llvm-project/clang/test/CodeGen/attr-mustprogress.c`
Purpose: verifies when Clang attaches `llvm.loop.mustprogress` metadata to loops based on language standard and `-ffinite-loops` / `-fno-finite-loops`. Key symbols are the loop families `f*`, `w*`, `d*`, `F/W/D`, plus metadata nodes `[[LOOP1]]`..`[[LOOP6]]`. Integration role is semantic lowering of forward-progress rules into loop metadata; risk is high because it depends on subtle standard-mode policy and exact branch shapes.

## `sources/llvm-project/clang/test/CodeGen/attr-naked.c`
Purpose: tests `naked` function emission, including implied `noinline`, coexistence with `always_inline`, no prolog/epilog generation, and skipped evaluation of variably modified parameters. Key symbols are `t1`..`t4` and attribute groups `[[NAKED_OPTNONE]]` / `[[NAKED]]`. Integration is ABI-sensitive prologue suppression; study note is that these checks intentionally look for `unreachable` and absence of `alloca`/`store`.

## `sources/llvm-project/clang/test/CodeGen/attr-no-outline.c`
Purpose: covers `[[clang::no_outline]]` and `-mno-outline` across C and C++, including top-level functions, blocks, lambdas, member functions, templates, and non-prototype C functions. Important configuration is `TEST_ATTR`, `-fblocks`, and the split `C`/`CXX` prefixes. Integration role is attribute reach and inheritance across synthesized closures; risk is broad because multiple entity kinds share attribute-set numbering.

## `sources/llvm-project/clang/test/CodeGen/attr-no-tail.c`
Purpose: checks that `not_tail_called` becomes `notail` on eligible direct calls, but not on indirect calls or calls to unattributed functions. Key symbols are `callee0`, `callee1`, `callee2`, `FuncTy`, and `foo0`. Integration is call-site lowering rather than callee attribute emission; study note is to compare the direct and indirect `callee1` cases.

## `sources/llvm-project/clang/test/CodeGen/attr-noinline.c`
Purpose: minimal smoke test that `__attribute__((noinline))` survives IR emission, verified by grepping the produced `.ll`. The only symbol is `t1`; no `FileCheck` structure is used. Integration role is extremely simple regression coverage; risk is low but the test is coarse because it only checks textual presence.

## `sources/llvm-project/clang/test/CodeGen/attr-noinline.cpp`
Purpose: exercises statement-scoped `[[clang::noinline]]` and `[[msvc::noinline]]` on ordinary calls, comma expressions, lambdas, loops, and overloaded operators, while showing that function-level `[[clang::noinline]]` on `noi()` does not imply call-site attributes. Key symbols are `foo`, `ms_noi_check`, `noi`, `ms_noi`, `baz`, and `operator==`. Integration is expression-level attribute lowering to call instructions; risk is sensitivity to how Clang groups subexpression calls.

## `sources/llvm-project/clang/test/CodeGen/attr-nomerge.cpp`
Purpose: validates `[[clang::nomerge]]` on calls, member operations, virtual dispatch, constructors/destructors, inline asm, traps, and builtins. Key symbols are classes `A`/`B`, `foo`, `f`, `fptr`, `g`, and the various constructor/destructor calls matched with `#[[ATTR0]]` or `#[[ATTR1]]`. Integration role is call-site anti-merge marking across many code paths; study note is that some dynamic dispatches remain unattributed while explicitly marked expressions do not.

## `sources/llvm-project/clang/test/CodeGen/attr-noreturn.c`
Purpose: checks how `noreturn` affects control flow, especially through function pointers and conditional operators, and contrasts GNU `__attribute__((noreturn))`, `_Noreturn`, and `[[noreturn]]`. Important symbols are `p`, `f`, `t1`..`t4`, and the three `test_conditional_*` functions. Integration is CFG/terminator generation rather than mere attribute printing; risk is semantic because only some conditional-function-pointer expressions are treated as definitely non-returning.

## `sources/llvm-project/clang/test/CodeGen/attr-noundef.cpp`
Purpose: surveys where Clang adds `noundef` in C++ ABI-lowered signatures: structs, unions, `this`, vectors, pointer-like exotic types, member pointers, `nullptr_t`, and `_BitInt`. Key namespaces `check_structs`, `check_unions`, `check_this`, `check_vecs`, and `check_exotic` isolate ABI categories across x86_64 and AArch64. Integration role is ABI contract testing for parameter/return attributes; risk is high because target-specific calling conventions materially change what can be marked `noundef`.

## `sources/llvm-project/clang/test/CodeGen/attr-nouwtable.c`
Purpose: ensures `__attribute__((nouwtable))` suppresses `uwtable` even when the TU is compiled with `-funwind-tables=2`. The only symbol is `test1`. Integration is attribute override against a global codegen policy; low complexity, but this is unwind-info ABI-adjacent.

## `sources/llvm-project/clang/test/CodeGen/attr-optnone.c`
Purpose: verifies that `optnone` implies `noinline`, suppresses `optsize`/`minsize`, but still allows `always_inline` callees to inline into an `optnone` function. Key symbols are `test2`, `test3`, and `test4`, compiled under default, `-Os`, and `-Oz`. Integration role is precedence testing among optimization-related attributes; study note is the explicit no-call check proving `test2` was inlined into `test4`.

## `sources/llvm-project/clang/test/CodeGen/attr-personality-failures.c`
Purpose: negative tests for `__personality__`, covering mismatched redeclarations, non-function operands, and misuse on variables. Symbols include `__swift_personality_v0/v1/v2`, `__swift_personality_int`, `function`, and `variable`. Integration is semantic validation under `-fexceptions`; risk is mostly diagnostic wording and source-location stability.

## `sources/llvm-project/clang/test/CodeGen/attr-personality.c`
Purpose: positive and neutral tests for custom exception personalities, plus non-effect checks for invalid-but-callable ordinary functions used as personality operands. Key symbols are `function_with_custom_personality`, `function_without_custom_personality`, `cleanup_int`, and the `__invalid_personality_*` family. Integration role is IR personality selection under exception-enabled codegen; study note is that only actual EH-relevant functions get personality clauses in IR.

## `sources/llvm-project/clang/test/CodeGen/attr-retain.c`
Purpose: verifies `retain` lowering to `llvm.used`/`llvm.compiler.used` metadata across constants, locals, globals, functions, `static`, `used`, and custom sections. Key symbols are `c0`, `foo.l0`, `g0`..`g4`, `f0`..`f2`. Integration is linker-retention signaling with binary-format-specific backend behavior deferred; risk is that exact placement between `llvm.used` and `llvm.compiler.used` is delicate.

## `sources/llvm-project/clang/test/CodeGen/attr-speculative-load-hardening.c`
Purpose: checks propagation of `-mspeculative-load-hardening` into the LLVM `speculative_load_hardening` function attribute, and omission under `-mno-speculative-load-hardening`. `test1` is the anchor function. Integration is command-line security-mode plumbing; low complexity, but tied to backend-recognized attribute spelling.

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-aarch64.c`
Purpose: extensive AArch64 function multiversioning coverage for `target_clones`, including clone emission, ifunc resolvers, inline definitions, default variants, duplicate-feature handling, and no-FMV fallback when `-fmv` is disabled. Key symbols are `ftc*`, `foo`, `main`, `__aarch64_cpu_features`, and the generated `.resolver` functions with feature-bit masks. Integration role is ABI-heavy multiversion lowering; risk is very high because checks pin exact resolver control flow, feature masks, linkage kinds, and attribute sets.

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv-invalid.c`
Purpose: ensures RISC-V `target_clones` rejects unsupported OS targets, emitting the “only supported on Linux” error. The only code symbols are `foo` and `bar`; the real configuration is `-triple riscv64 -target-feature +i`. Integration is frontend gating rather than IR structure; low complexity.

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones-riscv.c`
Purpose: validates RISC-V `target_clones` emission into weak ifuncs, alias helpers, clone functions, resolver priority order, and target-feature attribute strings. Key symbols are `foo1`..`foo9`, `bar`, `__riscv_feature_bits`, and the `.resolver` bodies that test feature masks for `m`, `zbb`, `zba`, `v`, `zvkt`, and priorities. Integration role is RISC-V FMV ABI/codegen; risk is high because resolver ordering and exact target-feature strings are tightly asserted.

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones.c`
Purpose: general x86/x86_64 `target_clones` coverage across Linux, Darwin, and Windows, showing ifunc-based dispatch on Itanium-like targets versus callable resolver bodies on Windows. Important symbols are `internal`, `foo`, `foo_dupes`, `unused`, `inherited`, `foo_inline*`, `foo_used_no_defn`, and `isa_level`, plus external CPU feature globals. Integration role is core multiversioning infrastructure across linkage kinds and platform ABIs; study note is to compare how the same source becomes an ifunc on ELF/Mach-O but a dispatcher function on COFF.

## `sources/llvm-project/clang/test/CodeGen/attr-target-crc32-x86.c`
Purpose: checks x86 target feature parsing around `crc32`, `sse4.2`, and `general-regs-only`, including order-dependent feature combinations. Key symbols are `test1`..`test7` using intrinsics or SSE4.2 string-compare builtins, with checks on emitted intrinsic calls and resulting `"target-features"` strings. Integration is target attribute parsing feeding intrinsic availability and feature strings; risk is moderate due to exact feature canonicalization.

## `sources/llvm-project/clang/test/CodeGen/attr-target-general-regs-only-x86.c`
Purpose: isolates `general-regs-only` parsing and ordering on x86. `f`, `f_before`, and `f_after` show that putting `general-regs-only` before or after `avx2` changes the final enabled feature set. Integration role is target-option parser regression coverage; study note is that later feature toggles can re-enable vector state after `general-regs-only`.

## `sources/llvm-project/clang/test/CodeGen/attr-target-mv-func-ptrs.c`
Purpose: checks how multiversioned function names decay to function pointers on ELF/Mach-O versus Windows. Key symbols are the multiversioned `foo`, typedef `FuncPtr`, `func`, and `bar`, with checks for using `@foo.ifunc` on ifunc platforms and `@foo.resolver` on Windows. Integration is ABI-visible function-pointer semantics for FMV; risk is high because taking a function’s address must pick the dispatch entrypoint, not a variant.

## `sources/llvm-project/clang/test/CodeGen/attr-target-mv-va-args.c`
Purpose: extends multiversioning tests to variadic functions and shows when Clang can use real ifuncs versus generated resolver wrappers on unsupported binaries like Windows, musl, and Fuchsia. Key symbols are the variadic `foo` overload set and `bar`; checks compare `@foo.ifunc` calls to `@foo.resolver(...)` calls. Integration is FMV dispatch for varargs ABI paths; risk is high because varargs calling convention and dispatcher signatures must match exactly.

## `sources/llvm-project/clang/test/CodeGen/attr-target-mv.c`
Purpose: broad x86 function multiversioning test using repeated `target(...)` definitions rather than `target_clones`, covering many CPU levels, inline emission, declarations-before-definitions, `used`, and PR50025 emission behavior. Important symbols are `foo`, `foo_internal`, `foo_inline`, `foo_decls`, `foo_multi`, `fwd_decl_*`, `changed_to_mv`, `foo_used*`, `pr50025*`, and the generated resolver functions. Integration role is the main FMV path for x86; risk is very high because it spans target ranking, resolver generation, linkage/comdat policy, and emission of otherwise-inline bodies.

## `sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv-invalid.c`
Purpose: negative OS gating test for RISC-V `target_version`, mirroring the `target_clones` invalid test. Symbols are `foo` and `bar`, but the key behavior is the Linux-only error. Integration is frontend policy validation.

## `sources/llvm-project/clang/test/CodeGen/attr-target-version-riscv.c`
Purpose: validates RISC-V `target_version` multiversioning with separate definitions instead of clone lists, including default version selection and priority ordering. Key symbols are `foo1`..`foo7`, `bar`, and the generated `.resolver` functions over `__riscv_feature_bits`. Integration role is the RISC-V alternate FMV spelling; study note is that priority ordering is encoded in resolver branch order, not only in metadata.

## `sources/llvm-project/clang/test/CodeGen/attr-target-x86-mmx.c`
Purpose: checks that an x86 target attribute enabling `sse2` still yields the expected `+mmx` feature set for MMX intrinsics. The function `shift` calls multiple `_mm_*` operations and the check only looks at the final `"target-features"` string. Integration is target-feature closure testing; low complexity.

## `sources/llvm-project/clang/test/CodeGen/attr-target-x86.c`
Purpose: focused parser/IR test for single-function x86 `target(...)` attributes: CPUs, feature groups, `no-*` forms, `tune=`, x86-64 ISA levels, `avx10.1`, and `prefer-256-bit`. Key symbols are `f_default`, `f_avx_sse4_2_ivybridge`, `f_no_sse2`, `f_sse4`, `f_no_sse4`, `f_tune_sandybridge`, `f_x86_64_v2/v3/v4`, `f_avx10_1`, and the prefer-bit toggles. Integration role is direct feature-string generation; risk is exact-string brittleness as the canonical feature list evolves.

## `sources/llvm-project/clang/test/CodeGen/attr-target-x87-softfp.c`
Purpose: verifies `target("x87")` and `target("no-x87")` on x86_64, both with and without global `-msoft-float`, making sure soft-float state is preserved independently of target feature toggles. Symbols are `foo` and `bar`. Integration is target-feature plus calling-convention policy interaction; study note is that `"use-soft-float"="true"` is orthogonal to `+x87/-x87`.

## `sources/llvm-project/clang/test/CodeGen/attr-tentative-definition.c`
Purpose: confirms attribute merging across tentative definitions, specifically `section` and `aligned` on repeated declarations of `arr`. The IR should produce one global with section `"datadata"` and alignment `16`. Integration is declaration-merging for globals; low complexity but ABI-relevant.

## `sources/llvm-project/clang/test/CodeGen/attr-used.c`
Purpose: checks lowering of `used` on globals, static functions, local statics, and tentative globals, with Darwin using `@llvm.used` and non-Darwin using `@llvm.compiler.used`. Key symbols are `g0`, `f0`, `f1.l0`, and `a0`. Integration is linker-retention metadata; risk is target-specific list selection.

## `sources/llvm-project/clang/test/CodeGen/attr-warning.c`
Purpose: counterpart to `attr-error.c`, verifying `warning("...")` lowers to `"dontcall-warn"` plus `!srcloc` on the call. Symbols `foo`, `bar`, `[[ATTR]]`, and `[[SRCLOC]]` mirror the error case. Integration is diagnostic metadata generation rather than control flow changes.

## `sources/llvm-project/clang/test/CodeGen/attr-weak-import.c`
Purpose: tests Darwin `weak_import` merging across declarations and definitions for variables. Symbols `A`..`E` cover cases where weak import is present before/after the definition or only on extern redeclarations, and checks ensure definitions still materialize as globals where expected. Integration is Mach-O linkage semantics; study note is that the test mainly guards against duplicated or suppressed symbol emission.

## `sources/llvm-project/clang/test/CodeGen/attr-weakref.c`
Purpose: exercises `weakref` for functions, including references to declared, defined, weak, and address-taken targets. Key symbols are `test1_f`..`test8_g` and their wrappers; checks distinguish `extern_weak` declarations from ordinary declarations/definitions. Integration is ELF symbol semantics and call/address lowering; risk is linkage-sensitive behavior.

## `sources/llvm-project/clang/test/CodeGen/attr-weakref2.c`
Purpose: analogous `weakref` coverage for variables instead of functions. Symbols `test1_f`..`test6_g` and consumers `test*_h/foo` show when the target global is `extern_weak`, external, or fully defined. Integration is ELF global reference lowering; low-to-moderate risk because storage class and declaration order both matter.

## `sources/llvm-project/clang/test/CodeGen/attr-x86-interrupt.c`
Purpose: verifies x86/x86_64 interrupt functions use `x86_intrcc`, are retained in `llvm.used`/`llvm.compiler.used`, and always carry `"disable-tail-calls"="true"` across Linux and Windows ABIs. Key symbols are `foo7` and `foo8`, with `uword` changing width by target. Integration role is interrupt ABI lowering; risk is target-specific used-list selection and parameter passing rules.

## `sources/llvm-project/clang/test/CodeGen/attribute-section-data-common.c`
Purpose: simple compile-only test ensuring a data declaration may use the Mach-O section string `"__DATA, __common"`. The symbol is `rtxc_log_A`. Integration is section attribute acceptance for data objects; there are no IR checks, so it mainly guards against rejection/crash.

## `sources/llvm-project/clang/test/CodeGen/attribute_constructor.c`
Purpose: smoke test that `__attribute__((constructor))` causes emission into `llvm.global_ctors`. Symbols are `foo` and external `bar`. Integration is constructor registration rather than function-body semantics.

## `sources/llvm-project/clang/test/CodeGen/attributes.c`
Purpose: a mixed legacy attribute coverage file spanning weak globals, sections, visibility, weak aliases, `weak_import`, `noreturn`, `nothrow`, `cold`, `hot`, `fastcall`, `nocf_check`, and builtin abort lowering. Key symbols range from `t1`..`t24` and globals `t5`, `t6`, `t12`..`t18`, with multiple attribute groups and call-site checks. Integration role is broad regression coverage of old IRGen attribute mappings; risk is moderate because many unrelated behaviors share one file.

## `sources/llvm-project/clang/test/CodeGen/auto.c`
Purpose: checks C23 `auto` type deduction in codegen for scalars, literals, `nullptr`, statement expressions, loops, and macros. Key functions are `basic_types`, `misc_declarations`, `loop`, and `macros`, with `alloca` type checks standing in for successful deduction. Integration is frontend type deduction feeding ordinary IRGen; study note is that comments mention an unresolved underspecified declaration case.

## `sources/llvm-project/clang/test/CodeGen/availability-check-anyappleos.c`
Purpose: verifies folding and runtime-check generation for `__builtin_available(anyAppleOS ...)` versus platform-specific checks on macOS, iOS, and Android. Key functions are `test_anyappleos_*`, `test_ios_check_on_macos`, `test_macos_check_on_ios`, and `test_priority`; the main dependency is `__isPlatformVersionAtLeast` on Apple OS targets only. Integration is semantic lowering of availability checks; risk is in exact platform ID selection and compile-time folding policy.

## `sources/llvm-project/clang/test/CodeGen/availability-check-driverkit.c`
Purpose: ensures DriverKit availability checks lower to `__isPlatformVersionAtLeast` with the right platform ID and version tuple. The only function is `use_at_available`. Integration is platform-specific availability lowering; low complexity.

## `sources/llvm-project/clang/test/CodeGen/available-externally-hidden.cpp`
Purpose: regression test that optimized-away `available_externally` functions become declarations with default visibility, not hidden, under `-fvisibility=hidden -O2`. Key symbols are `Filter`, `Sender`, `SyncMessageFilter`, `TestSyncMessageFilter`, and the thunk `_ZThn16_...Send`. Integration is visibility handling during optimization-driven emission suppression; risk is C++ ABI/mangling sensitive.

## `sources/llvm-project/clang/test/CodeGen/available-externally-suppress.c`
Purpose: checks when inline functions are emitted versus suppressed, especially at `-O0`, `-O2 -fno-inline`, and under `-flto`. Key symbols are `f0`, `f1`, `test`, and `test1`, with LTO expected to preserve `available_externally` for inlining decisions. Integration is emission policy under optimization/LTO; study note is that `always_inline` can eliminate call sites even when the function body itself is not materially emitted.

## `sources/llvm-project/clang/test/CodeGen/avoidTBAAonASMstore.cpp`
Purpose: ensures a store caused by MS-style inline asm output does not get TBAA metadata. The only function is `foo`, built for 32-bit x86 with `-fasm-blocks`. Integration is metadata hygiene around opaque asm side effects; low complexity but important for alias-analysis correctness.

## `sources/llvm-project/clang/test/CodeGen/avr/address-space-avr.c`
Purpose: checks AVR named address spaces (`__flash`, `__flash3`) on globals, local statics, function address spaces, and calls. Key symbols are `var0/1`, `f3var0/1`, `bar.var2`, `bar.f3var2`, `foo`, and `bar`; checks ensure addrspace(1)/addrspace(4) placement. Integration is AVR Harvard-memory lowering; risk is ABI-sensitive because function and object pointers live in different spaces.

## `sources/llvm-project/clang/test/CodeGen/avr/alias-avr.c`
Purpose: validates that AVR aliases use the program-memory function pointer address space, including type-mismatched aliases that require pointer casts. Symbols are `mul`, `multiply`, and `smallmul`. Integration is target-specific alias emission; low complexity but ABI-relevant.

## `sources/llvm-project/clang/test/CodeGen/avr/argument.c`
Purpose: detailed ABI test for AVR versus avrtiny argument passing, especially register exhaustion, varargs, struct-by-value, hidden sret pointers, and sign extension. Key symbols are `foo0`..`foob` and structs `s15`, `s32`, `s8_t`. Integration is target calling convention conformance; risk is high because these checks encode register-allocation policy differences between AVR subtargets.

## `sources/llvm-project/clang/test/CodeGen/avr/attributes/interrupt.c`
Purpose: minimal AVR attribute-lowering test for `interrupt`. The symbol `foo` should carry an IR attribute set containing `interrupt`. Integration is target-specific function attribute mapping; low complexity.

## `sources/llvm-project/clang/test/CodeGen/avr/attributes/signal.c`
Purpose: minimal AVR attribute-lowering test for `signal`. Like the interrupt file, it checks only that `foo` carries `signal` in the function attributes. Integration is straightforward target attribute plumbing.

## `sources/llvm-project/clang/test/CodeGen/avr/avr-builtins.c`
Purpose: checks AVR lowering of bit-manipulation and math builtins to LLVM intrinsics, and also verifies frontend type correctness via a no-diagnostics run with `-Wconversion`. Key symbols are `bitrev*`, `rotleft*`, `rotright*`, `byteswap*`, and `powi/powif/powil`. Integration is builtin-to-intrinsic mapping; study note is that AVR’s `double`/`long double` behavior is visible in the `powi` checks returning `float`.

## `sources/llvm-project/clang/test/CodeGen/avr/avr-flash.c`
Purpose: negative semantic test that `__flash*` variables must be `const`. The single function `foo` declares several illegal statics in flash address spaces and expects errors. Integration is target-address-space semantic enforcement before codegen.

## `sources/llvm-project/clang/test/CodeGen/avr/avr-inline-asm-constraints.c`
Purpose: broad AVR inline-asm constraint test covering register classes, immediate ranges, output constraints, and escape sequences that expand to device-dependent call/jump mnemonics. Key symbols are the many one-letter helper functions plus `escapeChar`; configuration varies across AVR25, AVR51, and AVR6. Integration is inline-asm constraint parsing and target asm-string expansion; risk is high because it depends on exact textual asm lowering.

## `sources/llvm-project/clang/test/CodeGen/avr/avr-unsupported-inline-asm-constraints.c`
Purpose: negative counterpart to the supported-constraint test, ensuring bad constraints or out-of-range immediates diagnose correctly. The only function is `foo`. Integration is frontend inline-asm validation; low complexity.

## `sources/llvm-project/clang/test/CodeGen/avr/builtin-function-start.c`
Purpose: checks `__builtin_function_start` on AVR, where function pointers live in program memory and the builtin result must be address-space-cast correctly. Symbols are `a` and global `e`. Integration is target-specific function-pointer constant formation; ABI-sensitive despite small size.

## `sources/llvm-project/clang/test/CodeGen/avr/functionptr-addrspace.c`
Purpose: verifies that function pointer locals on AVR are allocated as `ptr addrspace(1)`. The only symbol is local `p` in `main`. Integration is fundamental AVR type lowering for code pointers.

## `sources/llvm-project/clang/test/CodeGen/avr/issue-176830.c`
Purpose: regression test for a specific AVR inline-asm/function-pointer issue, checking that referencing `strlen` in inline asm uses the correct address space and constraint form. Key symbols are `strlen`, registers `__r24`/`__res`, and the `%~call %x2` asm. Integration is a combined test of builtin folding, register variables, and AVR function-address lowering; risk is exact-text fragility.

## `sources/llvm-project/clang/test/CodeGen/avr/return-value.c`
Purpose: ABI test for AVR versus avrtiny return conventions for small/medium/large structs and `long long`. Key symbols are `foo10`, `foo06`, `foo04`, `fooi64`, and structs `s10`, `s06`, `s04`. Integration role is return-value calling convention conformance; risk is high because hidden sret rules differ by subtarget and aggregate size.

## `sources/llvm-project/clang/test/CodeGen/basic-block-sections.c`
Purpose: checks assembly emission for `-fbasic-block-sections`, including `all`, `list=...`, unique section naming, and error handling for an empty list path. Key symbols are `world` and `another`; configuration flags drive `.section` output and split labels like `world.__part.1`. Integration is backend section-splitting control surfaced through Clang; risk is textual assembly brittleness.

## `sources/llvm-project/clang/test/CodeGen/big-atomic-ops.c`
Purpose: very broad IRGen coverage for C11 and GNU atomics, from scalar `load/store/rmw/cmpxchg` through lock-free queries, struct-sized library calls, initialization rules, and PCH serialization. Key symbols include `fi*`, `ff*`, `fp*`, `fc`, `fs*`, `lock_free`, `structAtomic*`, and `atomic_init_foo`. Integration role is core atomic lowering and fallback to libatomic for large objects; risk is high because it mixes ABI, builtin semantics, and exact IR instruction selection.

## `sources/llvm-project/clang/test/CodeGen/bit-int-ubsan.c`
Purpose: checks UBSan type-descriptor emission and instrumentation coverage for `_BitInt` under many sanitizer categories. Key symbols are `float_divide_by_zero`, `integer_divide_by_zero`, `implicit_*_truncation`, `array_bounds`, `float_cast_overflow`, and `negative_shift*`, with expected constant descriptors for `_BitInt(N)` types. Integration is sanitizer metadata/codegen for new integer types; risk is exact-constant brittleness and target dependence.

## `sources/llvm-project/clang/test/CodeGen/bitcast-based-lvalue.c`
Purpose: verifies `__builtin_bit_cast` from a function pointer to `long` produces the expected `ptrtoint`-style constant flow in IR. The sole symbol is `fn`. Integration is builtin lowering for constant-expression-like pointer reinterpretation; low complexity.

## `sources/llvm-project/clang/test/CodeGen/bitfield-2.c`
Purpose: a dense regression suite for packed/unaligned/straddling bitfields, record-layout dumping, and optimized correctness of loads/stores/reloads. Key symbols are structs/unions `s0`..`s9`, globals `g0`..`g8`, helpers `f*_load/store/reload`, and `test_*` functions whose optimized results are checked. Integration role is record layout plus bitfield IRGen correctness under optimization; risk is high because it depends on exact layout metadata and subtle access-width/alignment decisions.
