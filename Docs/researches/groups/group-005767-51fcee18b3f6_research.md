## `sources/llvm-project/clang/test/CodeGen/fp-contract-on-pragma.cpp`
Purpose: C++ IR regression test for `#pragma clang fp contract(on|off)` and its scoping rules. Important symbols are `fp_contract_1..7`, `template_muladd`, and `fp_contract_4<T>::method`, with `FileCheck` expecting either `@llvm.fmuladd` or separate `fmul`/`fadd` sequences under `%clang_cc1 -O3 -emit-llvm`. Dependencies are Clang pragma parsing, template instantiation, and LLVM fused-multiply-add lowering on the Itanium ABI triple. Integration role is guarding pragma state propagation across blocks, file scope, and templates; main risks are state leakage after compound scopes and incorrect fusion when the multiply result has multiple uses (`fp_contract_7`, PR25719).

## `sources/llvm-project/clang/test/CodeGen/fp-contract-pragma.cpp`
Purpose: same contract behavior coverage, but for standard `#pragma STDC FP_CONTRACT`. Key coverage expands beyond the previous file with `fp_contract_8..15`, checking how subtraction/negation canonicalize into `llvm.fmuladd` or intentionally stay as `fmul` plus `fsub`, so this file exercises both pragma semantics and expression normalization. Dependencies are C++ codegen, standard FP pragmas, and LLVM IR pattern matching under `-O3`. Risks/study notes: this is a dense catalog of corner cases where equivalent source forms should or should not fuse; assignments to temporaries (`fp_contract_14/15`) are the visible “do not contract” boundaries.

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-class.cpp`
Purpose: verifies `#pragma float_control(except, on/off)` interaction with C++ class member initializers. Symbols are classes `ON` and `OFF`, each with in-class initializer `float w = 2 + y() * z();`, and global instances `on`/`off`; `FileCheck` distinguishes constrained strict intrinsics versus normal FP ops in generated constructors. Dependencies are `-ffp-contract=on`, x86_64 Linux codegen, and constructor emission for nontrivial initializers. Integration role is narrow but important: class-scope pragma state must influence constructor-generated initializer code, and the risk is applying the wrong exception mode to initializer expressions.

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-pragma.cpp`
Purpose: comprehensive regression suite for `#pragma float_control`, `#pragma clang fp eval_method(...)`, and `#pragma STDC FENV_ACCESS`, spanning exception behavior, precision/fast-math, namespaces, templates, lambdas, and evaluation-width changes. Important symbols include `fp_precise_*`, `fff`, `check_precise`, `test_OperatorCall`, `mySub*`, `Div*`, and `main`; run lines cover multiple preprocessor modes (`EXCEPT`, `FENV_ON`, `NF128`) and targets. Dependencies are strict-floating-point mode, constrained intrinsics, fast-math flags, `__FLT_EVAL_METHOD__`, and target-specific extended precision (`x86_fp80`, AIX fallback). Integration role is high-value front-end coverage for FP option stacks and AST-to-IR metadata; risks are scope-stack bugs, template/lambda state capture mistakes, constant-folding when FENV should block it, and target-specific eval-method mismatches.

## `sources/llvm-project/clang/test/CodeGen/fp-floatcontrol-stack.cpp`
Purpose: stress test for nested `#pragma float_control(push/pop)` state stacking across functions, class initializers, and separate command-line FP modes. Key symbols are the macro-generated functions `fun_default`, `exc_on`, `exc_pop`, `precise_on/off/...`, plus classes `ON` and `OFF`, and `MyComplex::operator+`; checks focus on function attrs like `strictfp`, constrained intrinsics, `llvm.fmuladd`, and fast-math flags. Dependencies are preprocessor mode selection (`DEFAULT`, `EBSTRICT`, `FAST`, `NOHONOR`), IRBuilder FP option propagation, and constructor emission. Risks/study notes: this file is about state restoration correctness; if push/pop handling drifts, later functions inherit the wrong exception or precision behavior.

## `sources/llvm-project/clang/test/CodeGen/fp-function-attrs.cpp`
Purpose: validates that function-level IR attributes reflect mixed fast-math defaults plus local pragmas. Symbols are `test_default`, `test_precise_on_pragma`, `test_reassociate_off_pragma`, and `test_contract_on_pragma`; checks verify differing instruction flags and the `"no-signed-zeros-fp-math"` function attribute. Dependencies are `-ffast-math`, `-ffp-contract=fast` and `fast-honor-pragmas`, plus pragma-to-IR attribute plumbing. Integration role is ensuring per-function attribute summaries remain conservative when inner scopes disable parts of fast math; risk is over-marking a function as globally fast when some operations are precise.

## `sources/llvm-project/clang/test/CodeGen/fp-matrix-pragma.c`
Purpose: tests that `#pragma clang fp` flags are attached to matrix extension operations. Important symbols are matrix typedefs `fx2x2_t`/`ix2x2_t` and functions `fp_matrix_contract`, `fp_matrix_reassoc`, `fp_matrix_ops`, `fp_matrix_compound_ops`, `int_matrix_ops`; `FileCheck` expects `@llvm.matrix.multiply` plus `contract`/`reassoc` flags only for floating-point cases. Dependencies are `-fenable-matrix`, LLVM matrix intrinsics, and pragma handling in C mode. Integration role is extending scalar FP-option semantics into matrix lowering; risk is accidentally tagging integer matrix ops or dropping flags on compound-assignment lowering.

## `sources/llvm-project/clang/test/CodeGen/fp-options-to-fast-math-flags.c`
Purpose: small mapping test from command-line FP options to LLVM fast-math flags and argument `nofpclass` annotations. The only executable symbol is `test`, while run lines vary `-menable-no-nans`, `-menable-no-infs`, `-fno-signed-zeros`, `-mreassociate`, `-freciprocal-math`, `-fapprox-func`, `-funsafe-math-optimizations`, and `-ffast-math`. Dependencies are cc1 option parsing and IR call/instruction attribute emission. Integration role is a baseline contract for how front-end flags become IR semantics; risk is subtle drift in either call-site flags or parameter constraints.

## `sources/llvm-project/clang/test/CodeGen/fp-reassoc-pragma.cpp`
Purpose: regression coverage for `#pragma clang fp reassociate(on|off)` scope, file-level persistence, and template interaction. Symbols include `fp_reassoc_simple`, `fp_reassoc_scoped`, `template_reassoc`, `fp_file_scope_on/stop`, `fp_reassoc_many`, and `helper_func`; checks look for `reassoc`-flagged `fadd/fmul/fdiv` only where expected. Dependencies are C++ pragma parsing, LLVM fast-math flag emission, and file-scope pragma state. Risks/study notes: called functions do not inherit caller pragmas, so `fp_reassoc_call_helper` is the important non-propagation sentinel.

## `sources/llvm-project/clang/test/CodeGen/fp-reciprocal-pragma.cpp`
Purpose: equivalent coverage for `#pragma clang fp reciprocal(on|off)`, including interaction with `-freciprocal-math` and `reassociate(on)`. Key symbols are `base`, `fp_recip_simple`, `fp_recip_disable`, `template_recip`, `fp_file_scope_on/stop`, and `fp_recip_many`; checks look for the `arcp` fast-math flag on `fdiv` or transformed sequences. Dependencies are O3 optimization, pragma state management, and fast-math flag combination rules. Integration role is guarding reciprocal-approximation enable/disable semantics; risk is scope leakage or miscombining `arcp` with `reassoc`.

## `sources/llvm-project/clang/test/CodeGen/fp-strictfp-exp.cpp`
Purpose: ensures `-fexperimental-strict-floating-point` forces constrained intrinsics on a target/triple where support exists. The single symbol `fp_precise_1` must lower `a * b + c` to `llvm.experimental.constrained.fmul` followed by constrained `fadd`. Dependencies are MIPS64 triple selection, strict exception/rounding command-line flags, and constrained intrinsic emission. Integration role is a minimal “strict path enabled” canary; risk is silent fallback to ordinary FP ops.

## `sources/llvm-project/clang/test/CodeGen/fp-strictfp.cpp`
Purpose: opposite-side regression: with unsupported strict/rounding behavior on this target, Clang should warn and still emit normal `fmul`/`fadd` IR. The only symbol is `fp_precise_1`, and the test also validates diagnostic expectations via `-verify`. Dependencies are MIPS64 triple behavior without experimental strict mode and frontend warning emission. Study note: this pairs with `fp-strictfp-exp.cpp` to bracket supported versus unsupported constrained-intrinsic paths.

## `sources/llvm-project/clang/test/CodeGen/fp-template.cpp`
Purpose: tests that FP environment pragmas captured around template definitions affect instantiated IR correctly, even with delayed template parsing. Important symbols are `templ_01`, `templ_02`, `templ_03`, `func_01..03`, and `PR63542::stable_sort`; checks cover constrained add/sub, `strictfp` attributes, and preservation of rounding mode at definition time. Dependencies are `#pragma STDC FENV_ACCESS`, `FENV_ROUND`, C++ templates, and `-fdelayed-template-parsing`. Risks are particularly in delayed parsing: the file explicitly checks that later pragmas do not retroactively contaminate earlier template bodies.

## `sources/llvm-project/clang/test/CodeGen/fp128_complex.c`
Purpose: validates library-call lowering for compound assignment on `_Complex long double` for AArch64. Symbols are globals `a,b,c,d` and function `test_fp128_compound_assign`; checks expect calls to `__multc3` and `__divtc3`. Dependencies are target ABI rules for complex `fp128` arithmetic and compiler-rt/libgcc helper selection. Integration role is ABI correctness, not optimization; risk is selecting the wrong helper or scalarizing incorrectly.

## `sources/llvm-project/clang/test/CodeGen/fp16-ops-strictfp.c`
Purpose: exhaustive strict-FP lowering test for scalar/vector `__fp16` operations under `#pragma float_control(except, on)`, with and without native half support. Key symbols are global volatile test operands plus `foo` and `testTypeDef`; checks distinguish constrained `f16` intrinsics from promote-to-`f32` plus constrained truncate/extend sequences. Dependencies are target triple capabilities, `-fnative-half-type`, constrained intrinsics, conversion builtins, comparison opcode selection, and vector lowering. Integration role is broad ABI/tooling coverage for strict half precision; the main risk is missing exception metadata on any operator family or using the wrong precision path on mixed-type expressions.

## `sources/llvm-project/clang/test/CodeGen/fp16-ops.c`
Purpose: non-strict counterpart to the previous file, checking ordinary IR lowering for `__fp16` arithmetic, comparisons, conversions, compound assignments, and vector typedef use. Symbols and structure mirror the strict file: global operands, `foo`, and `testTypeDef`, with checks switching between native-half and promote-to-float paths. Dependencies are `-fnative-half-type`, scalar and vector half support, and normal IR instructions. Study note: reading this next to `fp16-ops-strictfp.c` is useful because it isolates “strict metadata/intrinsics” differences from the base half lowering rules.

## `sources/llvm-project/clang/test/CodeGen/fp16vec-ops.c`
Purpose: verifies vector-of-`__fp16` lowering for arithmetic, compound assignment, ternary selection, and comparisons on Apple ARM/x86 targets. Symbols are typedefs `half4`, `short4`, globals `hv0/hv1/sv0`, and test functions `testFP16Vec0..3`; checks show elementwise promote-to-`<4 x float>`, operate, then truncate back, plus comparison mask materialization through sign-extended integer vectors. Dependencies are vector extension semantics and half-vector lowering. Risks are incorrect compare-result shaping or direct half-vector ops appearing where these targets should still widen.

## `sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-double.c`
Purpose: covers constrained versus ordinary compare lowering for `double`, including quiet/signaling forms and builtin comparison helpers. Symbols are `QuietEqual`, `QuietNotEqual`, `SignalingLess*`, `QuietLess*`, `QuietUnordered`, and run modes for `ignore`, `strict`, `maytrap`, and `frounding-math`. Dependencies are constrained compare intrinsics `fcmp`/`fcmps`, metadata encoding of predicates and exception behavior, and builtin lowering. Integration role is semantic accuracy for strict FP comparisons; risk is using quiet when signaling is required or attaching wrong exception metadata.

## `sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-float.c`
Purpose: same compare-matrix as the previous file, but for `float`. Symbols mirror the `double` file and validate `llvm.experimental.constrained.fcmp.f32` / `fcmps.f32` selection. Dependencies and integration role are identical, but this file separately guards type-specific intrinsic overloading and front-end builtin mapping. Study note: together, the float and double variants catch accidental type-generalized regressions.

## `sources/llvm-project/clang/test/CodeGen/fpconstrained.c`
Purpose: minimal scalar arithmetic check for how front-end FP model settings map to either constrained intrinsics, `contract` FP ops, or fully `fast` operations in C mode. Symbols are globals `f0/f1/f2` and function `foo`; run lines cover strict model, precise contract, fast math with and without contract, and exception modes. Dependencies are command-line flag combinations and LLVM IR selection for `fadd`. Integration role is a concise reference test for the policy matrix; risk is collapsing distinct modes into the same IR.

## `sources/llvm-project/clang/test/CodeGen/fpconstrained.cpp`
Purpose: same FP model matrix as `fpconstrained.c`, but inside C++ exception-handling/destructor emission. Important symbols are template `aaaa`, its destructor `~aaaa`, class `d`, and `foo`; the checked floating-point addition appears in the destructor catch path. Dependencies are C++ EH codegen, template instantiation, and strict/fast FP lowering. Integration role is ensuring FP model plumbing survives nontrivial EH CFG construction; risk is different IRBuilder state inside landing pads and cleanup blocks.

## `sources/llvm-project/clang/test/CodeGen/fread-inline-builtin-late-redecl.c`
Purpose: regression for inline builtin shadowing: a compiler-generated `*.inline` helper must disappear once an external definition is later provided. Symbols are `strlen` declarations/definitions, `chesterfield`, `_strlen`, and `blutch`; `CHECK-NOT: strlen.inline` is the core assertion. Dependencies are GNU inline semantics, builtin handling, and late redeclaration cleanup in IR emission. Risk is duplicate or wrong-linkage helper emission when the definitive external symbol arrives late.

## `sources/llvm-project/clang/test/CodeGen/fseparate-named-sections.c`
Purpose: tests `-fseparate-named-sections` assembly emission for user-named text/data sections. Symbols are `f`, `g`, globals `i`, `j`; checks compare plain `.section custom_*` emission versus `unique,<id>` section variants when separation is enabled. Dependencies are x86 backend asm printer and section selection logic. Integration role is object-layout/tooling correctness; risk is section coalescing when users requested per-symbol uniqueness.

## `sources/llvm-project/clang/test/CodeGen/func-aligned.c`
Purpose: verifies function alignment attribute lowering into LLVM IR. The only symbol is `foo`, declared `__attribute__((aligned(64)))`, and `FileCheck` expects `define ... align 64`. Dependencies are attribute parsing and function IR attribute emission on Darwin/x86_64. Integration role is tiny but ABI-relevant: backend consumers rely on IR alignment hints being preserved.

## `sources/llvm-project/clang/test/CodeGen/func-attr.c`
Purpose: checks IR function attributes and argument `nofpclass` constraints under different unsafe/fast FP flag combinations. The only symbol is `foo(float a, float b)`, with checks on parameter annotations and function attrs like `"no-signed-zeros-fp-math"` and `"no-trapping-math"`. Dependencies are command-line option mapping into function attributes. Risk is overconstraining parameters only under some fast-math combinations, especially `-ffast-math` versus `-funsafe-math-optimizations`.

## `sources/llvm-project/clang/test/CodeGen/func-decl-cleanup.c`
Purpose: minimal non-crash regression around typedef’d function types and tentative declarations. Symbols are typedef `fn_t`, declarations `a` and `b`, and the definition of `b()`. There are no `FileCheck` assertions, so the integration role is simply “emit LLVM without cleanup-state corruption.” Study note: the visible concern is declaration bookkeeping, not runtime semantics.

## `sources/llvm-project/clang/test/CodeGen/func-in-block.c`
Purpose: ensures `__func__` inside a block literal gets the synthesized block-invoke name, not the enclosing function’s name. Symbols are external `PRINTF`, `B`, `main`, and the generated constant `@__func__.__main_block_invoke` checked in IR. Dependencies are Apple blocks codegen and `__func__` string constant synthesis. Risk is incorrect debug/user-visible function-name materialization inside nested block bodies.

## `sources/llvm-project/clang/test/CodeGen/func-ptr-cast-decl.c`
Purpose: no-diagnostics regression for casting a function to an incompatible function-pointer type and calling it. Symbols are `q_sk_num`, typedef `fptr`, and function `a`. Dependencies are permissive C codegen around function-pointer reinterpretation; there is no IR content asserted. Integration role is “don’t reject or crash” for legacy C patterns.

## `sources/llvm-project/clang/test/CodeGen/func-return-member.c`
Purpose: validates extraction of nested aggregate members from a returned struct value, including complex members. Symbols are nested structs `frk/faz/fuz`, external `foo`, globals `X/F/C`, and functions `bar`, `bun`, `ban`. Dependencies are ABI return handling for nested structs and `_Complex float` member access. Risk is misaddressing nested return temporaries or mishandling complex subobject extraction.

## `sources/llvm-project/clang/test/CodeGen/funccall.c`
Purpose: tiny source/IR correspondence example for a simple function call and global variable mutation. Symbols are static `q`, `foo`, and `main`; the only run instruction is `echo foo`, suggesting this file is paired externally with `funccall.ll`. Integration role is likely educational or baseline fixture rather than active semantic checking. Study note: no `FileCheck` means the visible value is the stable source shape.

## `sources/llvm-project/clang/test/CodeGen/function-alignment.c`
Purpose: tests interaction between global `-function-alignment` and explicit per-function `__aligned__` attributes. Symbols are `f` and `g`, with checks showing `f` adopts 16/32-byte alignment from cc1 flags while `g` remains fixed at 64. Dependencies are function attribute precedence rules in IR emission. Risk is command-line alignment overriding an explicit source attribute.

## `sources/llvm-project/clang/test/CodeGen/function-attributes.c`
Purpose: broad attribute lowering test for ABI sign/zero extension, inline/noreturn/const/returns_twice/stackrealign, and call-site attribute propagation. Important symbols span `f0..f20`, `f9_t`, `f10_t`, `f17`, `setjmp`, `_setjmp`; checks validate both function definitions and call attributes. Dependencies are target ABI rules, C/C99 modes, and numerous source attributes. Integration role is core IR contract coverage; risks are wrong ABI extensions on small integers and missing special attrs on functions or indirect effects on calls.

## `sources/llvm-project/clang/test/CodeGen/function-min-vector-width.c`
Purpose: verifies lowering of `__min_vector_width__` to LLVM’s `"min-legal-vector-width"` attribute. The only symbol is `foo`, annotated with `128`. Dependencies are attribute parsing and IR emission on x86_64. Integration role is backend feature-control correctness for vector legalization.

## `sources/llvm-project/clang/test/CodeGen/function-sections.c`
Purpose: checks `-ffunction-sections` and `-fdata-sections` assembly output both directly and through a ThinLTO backend path. Symbols are `hello` and `world`; checks compare plain placement with `.text.world` or `.rodata.hello` section naming under the relevant flags. Dependencies are x86 asm emission, section assignment, and preservation through ThinLTO IR/backend handoff. Risk is losing per-symbol sectioning during LTO re-emission.

## `sources/llvm-project/clang/test/CodeGen/function-target-features.c`
Purpose: ensures function-level `target-cpu` and `target-features` attributes reflect explicit cc1 target flags. The only symbol is `foo`, while multiple run lines vary CPUs and features (`+avx`, `+avx512*`, `-avx`, `+soft-float`). Dependencies are target feature canonicalization and IR attribute emission across x86, SPARC, ARM, and MIPS triples. Integration role is backend selection correctness; risk is emitting spurious CPU attrs or dropping negative features.

## `sources/llvm-project/clang/test/CodeGen/functions.c`
Purpose: mixed bag of function-call and function-type regressions: old-style declarations, struct return, too-many-args warning, qualifier-insensitive params, incomplete types, function-address decay, and passing function pointers to functions taking function pointers. Important symbols include `foo`, `g`, `f1..f8_test`, `test9`, `b`, `main`, plus struct `foo` and incomplete `struct Incomplete`. Dependencies are C front-end compatibility behavior, call lowering, and warning emission. Integration role is stability across legacy and ill-formed-but-tolerated C patterns; risks are crashes in type canonicalization or incorrect pointer/function lowering.

## `sources/llvm-project/clang/test/CodeGen/funique-sections.c`
Purpose: tests `-fno-unique-section-names` with function/data sections on ELF. Symbols are `hello` and `world`; plain checks expect repeated generic `.text` / `.rodata` sections marked `unique`, while the default unique-name mode emits `.text.world` and `.rodata.hello`. Dependencies are x86 section emission and naming policy. Study note: this distinguishes uniqueness of section identity from uniqueness of section names.

## `sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-1.c`
Purpose: expected-error regression for unsupported Itanium-compatible layout under MS C++ ABI when using `__attribute__((gcc_struct))`. The anonymous struct `t1` is enough to trigger the diagnostic. Dependencies are target triple `x86_64-pc-windows-msvc` and layout-mode validation. Integration role is diagnostics/unsupported-feature coverage; risk is silent acceptance of an ABI mode Clang cannot honor.

## `sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-2.c`
Purpose: same unsupported-layout diagnostic, but via `-fms-layout-compatibility=itanium` instead of explicit `gcc_struct`. Symbol `t1` again triggers the expected error. Dependencies are MSVC triple plus the compatibility option. This pairs with the previous file to cover both source-driven and flag-driven entry points into the unsupported mode.

## `sources/llvm-project/clang/test/CodeGen/gcc_struct.c`
Purpose: positive counterpart to the MSVC TODO files, checking `gcc_struct` layout on GNU-like targets and under `#pragma ms_struct`. Symbols are anonymous structs `t1` and `t2` with bit-fields, guarded by `_Static_assert(sizeof(...) == 4)`. Dependencies are target triples, bit-field layout rules, and interaction between `gcc_struct` and `ms_struct`. Integration role is ABI layout correctness; risk is pragma/attribute precedence breaking size guarantees.

## `sources/llvm-project/clang/test/CodeGen/gh64876.cpp`
Purpose: regression for huge `size_t` constants in builtin string/memory calls, ensuring `0xffffffffffffffff` is preserved as `i64 -1`. Symbols are function `f` and builtin calls to `__builtin_strncmp`, `memcmp`, `bcmp`, `wmemcmp`, `memchr`, `wmemchr`. Dependencies are builtin lowering and integer literal/sign representation. Risk is truncation, constant-fold mishandling, or incorrect unsigned-to-signed IR spelling.

## `sources/llvm-project/clang/test/CodeGen/glibc_ptr_align.c`
Purpose: checks that pointer-alignment idioms modeled on glibc do not get `inbounds` GEP when the computed base may be constant null, but do when the null-vs-base choice is runtime-dependent. Symbols are `glibc_ptr_align`, `glibc_ptr_align_commuted`, and `glibc_ptr_align_non_constexpr`. Dependencies are pointer arithmetic canonicalization, constant folding of `sizeof(long) < sizeof(void*)`, and `inbounds` safety rules. Integration role is optimizer-safety oriented; risk is incorrectly promising provenance/UB properties via `inbounds`.

## `sources/llvm-project/clang/test/CodeGen/global-blocks-win32.c`
Purpose: Win32 blocks runtime setup test for a global block literal. Symbols are global block variable `x`, emitted `@__block_literal_global`, imported runtime symbol `_NSConcreteGlobalBlock`, constructor pointer `@.block_isa_init_ptr`, and initializer function `.block_isa_init`. Dependencies are `-fblocks`, MSVC ABI lowering, DLL import handling, and CRT init section placement. Integration role is ABI/runtime glue correctness; risk is wrong `isa` initialization or missing early constructor registration.

## `sources/llvm-project/clang/test/CodeGen/global-decls.c`
Purpose: validates LLVM linkage for weak extern declarations, weak tentative globals, weak initialized globals, and weak functions. Symbols are `g0_ext`, `g1_ext`, `g0_common`, `g0_def`, `g1_def`, and `f0` forcing references. Dependencies are ELF linkage mapping and weak attribute semantics. Integration role is object/linker contract coverage; risk is mixing up `extern_weak`, `weak`, or common/tentative treatment.

## `sources/llvm-project/clang/test/CodeGen/global-init.c`
Purpose: covers many global-initializer edge cases: redefinition from tentative to initialized, weak constants, `selectany`, partial aggregate init, wide-string array init, negative-to-unsigned initialization, and sectioned tentative definitions. Important symbols are globals `a`, `b`, `c`, `d`, `e`, `FewInits`, `l`, `yuv_types`, `x`, `uint_max`. Dependencies are constant initializer building, linkage rules, section assignment, and padding/aggregate layout. Integration role is a broad static-initialization regression suite; risk is emitting `common` when an initializer or explicit section forbids it.

## `sources/llvm-project/clang/test/CodeGen/global-with-initialiser.c`
Purpose: simple fixture containing many scalar, array, string, floating, long-double, and struct global initializers. Symbols are the listed globals plus `struct Struct` and `globalStruct`. There are no explicit checks, so the visible integration role is “emit all these initializer forms successfully.” Study note: useful as a baseline corpus for initializer lowering rather than a precise regression target.

## `sources/llvm-project/clang/test/CodeGen/globalinit.c`
Purpose: another general initializer corpus, mixing arrays, extern/intern globals, string truncation/extension, static local initialization, boolean normalization, enum constants, binary operators, and forward tentative arrays. Symbols include `A`, `x`, `y`, `g`, `mb_ptr2len`, `string`, `string2`, `test`, `booltest`, `c`, `d`, `array`. Dependencies are static storage initialization rules and C object semantics. Integration role is mostly non-crash and breadth coverage.

## `sources/llvm-project/clang/test/CodeGen/guard_nocf.c`
Purpose: verifies lowering of `__declspec(guard(nocf))` / `__attribute__((guard(nocf)))` to `"guard_nocf"` call attributes on indirect calls, including inlining behavior. Important symbols are `target_func`, `func_ptr`, `nocf0`, `nocf0_gnu_style`, `cf0`, `nocf1`, `nocf2`, `nocf3`, and `cf1`. Dependencies are Windows control-flow-guard attribute handling for MSVC and MinGW targets. Integration role is security-sensitive backend metadata correctness; risks are missing the attribute where required or incorrectly propagating it through inlining.

## `sources/llvm-project/clang/test/CodeGen/hexagon-brev-ld-ptr-incdec.c`
Purpose: Hexagon builtin regression ensuring pointer post-inc/dec arguments to `__builtin_brev_ld*` are evaluated once and typed correctly. Symbols are `brev_ptr_inc`, `brev_ptr_dec`, `brev_ptr_half`, `brev_ptr_byte`; checks watch `llvm.hexagon.L2.load*` intrinsics, pointer increments, and store widths. Dependencies are Hexagon builtin lowering, side-effect ordering, and integer-width-specific variants. Risk is double-evaluating `&*p1++` or storing with the wrong element width.

## `sources/llvm-project/clang/test/CodeGen/hexagon-brev-store-elm.c`
Purpose: tests dead-store elimination opportunities around Hexagon bit-reversed load builtins when the temporary destination is or is not subsequently observable by address. Symbols are `brev_store_elimination_test1..4`, plus externs `add` and `sub`. Dependencies are builtin lowering and optimization of destination temporaries in IR generation or later passes. Integration role is correctness-plus-optimization: stores should vanish when the temp is only a value, but remain when its address escapes.

## `sources/llvm-project/clang/test/CodeGen/hexagon-check-builtins.c`
Purpose: syntax/semantic diagnostic test for Hexagon builtin immediate-argument validation. Symbols are `foo` and `bar`, using `__builtin_HEXAGON_S4_extract` and `__builtin_HEXAGON_L2_loadri_pci` with out-of-range and misaligned arguments. Dependencies are builtin signature metadata and front-end constant-range checking under `-fsyntax-only -verify`. Integration role is diagnostic quality; risk is accepting invalid encodings or issuing incomplete errors.

## `sources/llvm-project/clang/test/CodeGen/hexagon-empty-cpu-feature.c`
Purpose: ensures an empty Hexagon feature string does not produce a bogus warning about `'+'` being unrecognized. The file has no symbols. Dependencies are target feature parsing and diagnostic handling. Integration role is a parser hygiene regression.

## `sources/llvm-project/clang/test/CodeGen/hexagon-hvx-abi.c`
Purpose: validates ABI lowering of HVX vector and vector-pair types parameterized by `__HVX_LENGTH__`. Symbols are typedefs `HVX_Vector`, `HVX_VectorPair` and functions `foo` and `bar`; checks compare 64B versus 128B feature modes by inspecting IR vector widths in function signatures. Dependencies are Hexagon target features `+hvxv66` and `+hvx-length{64,128}b`. Integration role is ABI signature correctness for binary interfaces using HVX types.

## `sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm-reg-names.c`
Purpose: exhaustive register-name acceptance test for Hexagon inline asm clobbers, including scalar, predicate, control, special, HVX vector, and grouped-register names. Each `test_*` function is a one-case probe; the checks verify the exact clobber string appears in emitted `asm sideeffect`. Dependencies are inline asm register-name parsing and target-specific register namespace mapping. Integration role is assembler-interface correctness; risk is renaming, rejecting, or mis-encoding valid user register names.

## `sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm.c`
Purpose: tests operand-constraint lowering for Hexagon inline asm, including HVX vector registers and special addressing constraints. Symbols are vector typedef `v64`, global `g`, and functions `foo` and `fred`; checks validate `"=q,v,v"` vector constraints and `"s"` symbolic-address handling, plus memory clobber preservation. Dependencies are Hexagon asm constraint parsing and HVX type lowering. Integration role is front-end to backend asm contract coverage.

## `sources/llvm-project/clang/test/CodeGen/hexagon-linux-vararg.c`
Purpose: detailed ABI test for Hexagon Linux `va_list` lowering, including register/stack spill areas, alignment of 64-bit and struct arguments, and struct copy-out from variadics. Important symbols are `struct AAA`, global `aaa`, functions `foo`, `test_align`, `struct LargeAligned`, and `test_large_aligned_vaarg`. Dependencies are target-specific varargs ABI layout, `llvm.va_start/end`, alignment masking, and memcpy-based aggregate extraction. Integration role is ABI-critical; risks are off-by-one register-area advancement or incorrect alignment masks, especially the explicit `-8` mask note.

## `sources/llvm-project/clang/test/CodeGen/hidden-alias-to-internal-function.c`
Purpose: regression for creating a hidden alias to an internal function without crashing. Symbols are `foo` and alias declaration `bar`; checks expect `@bar = hidden alias ... @foo` and `foo` as `internal`. Dependencies are alias emission and visibility attributes on ELF-like targets. Integration role is linker-visible symbol graph correctness.

## `sources/llvm-project/clang/test/CodeGen/hidden-visibility.c`
Purpose: simple visibility test ensuring `__visibility__("hidden")` on a global produces hidden IR linkage metadata. The only symbol is `X`. Dependencies are attribute parsing and global visibility emission. Integration role is minimal but ABI-facing.

## `sources/llvm-project/clang/test/CodeGen/homogeneous-aggregates.c`
Purpose: ABI classification test for homogeneous FP aggregates across Arm AAPCS and PowerPC, including zero-width bit-field edge cases and C versus C++ differences. Important symbols are structs `Floats`, `Doubles`, `Mixed`, `FloatsBF`, `DoublesBF` and handlers `Handle*`; checks compare IR signatures rather than bodies. Dependencies are target ABI lowering, source-language mode, and `extern "C"` neutrality. Integration role is high-value ABI coverage; the notable study point is the divergence between Arm “after layout” logic and PowerPC’s language-sensitive behavior.

## `sources/llvm-project/clang/test/CodeGen/hwasan-globals.cpp`
Purpose: tests HWASan instrumentation and opt-out behavior for globals, static locals, string literals, attributes, and ignorelists. Symbols are globals `global`, `attributed_global`, `disable_instrumentation_global`, `ignorelisted_global`, `external_global`, plus `func` and included `extra_global` from the extra source. Dependencies are AArch64 Android HWASan instrumentation, `no_sanitize("hwaddress")`, `disable_sanitizer_instrumentation`, and ignorelist processing. Integration role is sanitizer metadata correctness; risks are over-instrumenting ignored objects or failing to create the shadow/tag companions for normal globals.

## `sources/llvm-project/clang/test/CodeGen/hwasan-new-pm.c`
Purpose: ensures both HWASan and KHWASan still mark functions under the new pass manager at `O0` and `O1`. The only symbol is `foo`, and the check is simply that the emitted function carries `sanitize_hwaddress`. Dependencies are sanitizer pipeline hookup and pass-manager selection. Integration role is build-system/pipeline coverage rather than code-shape detail.

## `sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis-with-array-bounds.c`
Purpose: verifies that HWASan stack instrumentation cooperates with array-bounds sanitizer analysis and skips redundant access checks when stack-safety info is enabled. Symbols are `f`, `foo`, and `bar`; checks compare presence of `llvm.hwasan.check.memaccess.shortgranules` under `-hwasan-use-stack-safety=true/false`. Dependencies are AArch64 HWASan, array-bounds sanitizer, optimization, and stack-safety analysis. Integration role is performance/correctness tuning for sanitizer interplay.

## `sources/llvm-project/clang/test/CodeGen/hwasan-stack-safety-analysis.c`
Purpose: base version of the previous test without array-bounds, checking whether stack-safety can eliminate stack-tag generation on a local buffer. The symbol is `main`; checks look for the absence/presence of `__hwasan_generate_tag` depending on analysis mode and optimization level. Dependencies are AArch64 HWASan, `-mllvm -hwasan-use-stack-safety`, and optimization-driven analysis enablement. Risk is missed optimization or unsafe elision of tags.

## `sources/llvm-project/clang/test/CodeGen/iamcu-abi.c`
Purpose: validates basic data layout and local stack alignment under the `i386-pc-elfiamcu` ABI. Symbols are `food`, `fooll`, `fooull`, `foold`, and test functions `testdouble`, `testlonglong`, `testunsignedlonglong`, `testlongdouble`; checks focus on target datalayout/triple and 4-byte stack alignment for wide scalars. Dependencies are IAMCU ABI lowering and long-double mapping to `double`. Integration role is ABI signature/storage correctness.

## `sources/llvm-project/clang/test/CodeGen/ibm128-unsupported.c`
Purpose: expected-error test for OpenMP offload when the device target lacks `__ibm128` support. Symbols are `foo` and `loop`; the host compiles to bitcode first, then the device compile diagnoses the unsupported call inside `#pragma omp target parallel`. Dependencies are host/device OpenMP compilation, aux triple handling, and type-support validation. Integration role is cross-target semantic diagnostics.

## `sources/llvm-project/clang/test/CodeGen/ifunc-win.c`
Purpose: tests Windows lowering of GNU-style `ifunc` into resolver-backed global function pointers plus a constructor for initialization. Important symbols are `foo`, `foo_ifunc`, `f1`, `f2`, `bar`, `goo`, `goo_ifunc`, `bar2`, `hoo`, `hoo_ifunc`, and `global`; checks validate indirect-call lowering and sanitizer-related resolver attrs. Dependencies are AArch64 Windows target, constructor registration via `llvm.global_ctors`, and ifunc emulation strategy. Integration role is ABI/runtime correctness on a platform without native ELF ifunc; risks are missing initialization or instrumenting resolvers when sanitizers should suppress that.

## `sources/llvm-project/clang/test/CodeGen/ifunc.c`
Purpose: native ifunc lowering test across ELF, Mach-O-style targets that still accept the syntax, AVR addrspace(1), and sanitizer modes. Symbols mirror the Windows file: `foo`, `foo_ifunc`, `goo`, `goo_ifunc`, `hoo`, `hoo_ifunc`, `bar`, `bar2`, and `global`. Dependencies are `ifunc` IR emission, target-specific pointer address spaces, and `disable_sanitizer_instrumentation` on resolver functions. Integration role is symbol/ABI correctness plus sanitizer hygiene for resolvers.

## `sources/llvm-project/clang/test/CodeGen/ignore-overflow-pattern-false-pos.c`
Purpose: negative test for UBSan overflow-pattern suppression, making sure “almost matching” idioms still keep overflow handlers. Symbols are extern globals `a,b,c`, `some`, and functions `close_but_not_quite`, `function_calls`, `not_quite_a_negated_unsigned_const`. Dependencies are signed/unsigned overflow sanitizers and the ignore-pattern matcher. Integration role is preventing overbroad suppression; risk is users losing real diagnostics because heuristics matched too much.

## `sources/llvm-project/clang/test/CodeGen/ignore-overflow-pattern.c`
Purpose: positive counterpart, checking that specific noisy idioms are exempted from overflow sanitizer instrumentation when configured. Important symbols are `basic_commutativity`, `arguments_and_commutativity`, `pointers`, `structs`, `nestedstructs`, `constants`, `common_while`, `negation`, `function_call`, with globals/structs supplying operands. Dependencies are UBSan overflow instrumentation and configurable ignore-pattern categories (`add-*`, `negated-unsigned-const`, `unsigned-post-decr-while`). Integration role is policy regression coverage; study note: the file explicitly distinguishes structural pattern matches from false positives.

## `sources/llvm-project/clang/test/CodeGen/imaginary.c`
Purpose: verifies Clang diagnoses unsupported `_Imaginary` types without crashing during IR generation. The only symbol is `double _Imaginary foo`. Dependencies are semantic diagnostics for unsupported language extensions. Integration role is error-path stability.

## `sources/llvm-project/clang/test/CodeGen/implicit-arg.c`
Purpose: non-crash/compatibility test for calling a K&R-style static declaration with no prototype and then defining it with an explicit parameter. Symbols are `bar` and `foo`. Dependencies are old C implicit-argument rules and warning suppression via `-Wno-error=return-type`. Integration role is legacy C compatibility, with the visible risk being mismatched call/definition handling.

## `sources/llvm-project/clang/test/CodeGen/import-call-optimization.c`
Purpose: confirms `-import-call-optimization` sets a module flag/metadata entry in emitted LLVM IR. The only symbol is `f`, but the real checked artifact is `!"import-call-optimization", i32 1`. Dependencies are cc1 option-to-module-flag plumbing. Integration role is pass-pipeline configuration visibility.

## `sources/llvm-project/clang/test/CodeGen/incomplete-function-type-2.c`
Purpose: regression for incomplete function return types used via typedefs and function pointers, ensuring codegen does not crash and emits a callable pointer parameter. Symbols are forward-declared `struct test10_B`, typedef `test10_F3`, functions `test10_foo`, `test10_b`, and `test10_bar`. Dependencies are function-type canonicalization before full record completion. Integration role is robustness around incomplete-type state in `CodeGenTypes`.

## `sources/llvm-project/clang/test/CodeGen/incomplete-function-type-function-addrspace.c`
Purpose: AVR-specific version of the incomplete-function-type regression, additionally checking function address space propagation. Symbols mirror the previous file, but checks require `addrspace(1)` on functions, pointers, allocas, and calls. Dependencies are AVR Harvard-style function address spaces plus incomplete-type handling. Integration role is ABI correctness for function pointers under delayed type completion.

## `sources/llvm-project/clang/test/CodeGen/incomplete-function-type.c`
Purpose: another incomplete-function-type stability test, covering enums, structs, function pointers, and old-style prototypes before type completion. Symbols are `test1f/test1`, `test2f/test2`, `test3f/test3`, enum `teste1`, structs `tests2/tests3`, and `f0`. Dependencies are non-opaque struct emission and incremental type completion. Integration role is robustness of IR type construction across forward declarations.

## `sources/llvm-project/clang/test/CodeGen/indirect-goto.c`
Purpose: optimizer sanity test for GNU computed goto with local-label address arrays, including one automatic and one static const table. Symbols are `foo`, `foo2`, and `main`; the run line simply greps for `ret i32 2520`, relying on O3 to constant-fold the final result. Dependencies are label-address extensions, indirect goto lowering, and aggressive optimization/constant propagation. Integration role is both feature support and optimizer correctness.

## `sources/llvm-project/clang/test/CodeGen/indirect-noundef.cpp`
Purpose: checks `noundef` analysis on direct and indirect calls in C++, including a union-return case that should not gain `noundef`. Symbols are union `u1`, globals `indirect_callee_int_ptr`/`indirect_callee_union_ptr`, functions `indirect_callee_int`, `indirect_callee_union`, and `main`. Dependencies are IR function type attributes, indirect-call lowering, and interaction with memory-sanitizer param/retval options. Integration role is precise ABI contract emission; risk is over-applying `noundef` to union-typed values.

## `sources/llvm-project/clang/test/CodeGen/indirect-tls-seg-refs.c`
Purpose: verifies `-mno-tls-direct-seg-refs` turns into the `"indirect-tls-seg-refs"` function attribute, while the default mode does not. The only symbol is `test1`. Dependencies are x86 target feature flag plumbing into function attrs. Integration role is backend codegen steering for TLS access form.

## `sources/llvm-project/clang/test/CodeGen/init-memset.c`
Purpose: checks IRGen heuristics for stack aggregate initialization choosing `llvm.memcpy` versus `llvm.memset` plus stores. Symbols are helper `use` and test functions `test_small`, `test_small_same`, `test_different`, `test_all_zeros`, `test_all_a`, `test_most_zeros`, `test_most_a`, `test_pointers`. Dependencies are constant initializer recognition and local aggregate init lowering at `-O0`. Integration role is code-shape quality; risks are missing memset opportunities or incorrectly folding nonuniform patterns.

## `sources/llvm-project/clang/test/CodeGen/init-randomized-struct-fwd-decl.c`
Purpose: regression that forward declarations introduced by Clang do not prevent field-layout randomization under `-frandomize-layout-seed`. Symbols are structs `foo`, `baz`, forward-declared `bar`, `enum qux`, and functions `t1`, `t2`; checks assert field `f` is no longer at element index 0. Dependencies are randomized-struct-layout machinery and synthetic type declarations. Integration role is security-hardening correctness.

## `sources/llvm-project/clang/test/CodeGen/init-with-member-expr.c`
Purpose: simple initializer test for taking the address of a struct member in a global initializer, plus a local const array-of-struct initialization used in a call. Symbols are `struct test`, extern `t`, global `b = &t.a`, typedef `mark_header_t`, `foo`, and `is_rar_archive`. Dependencies are constant-expression evaluation for member addresses and aggregate literal initialization. Integration role is basic initializer lowering stability.
