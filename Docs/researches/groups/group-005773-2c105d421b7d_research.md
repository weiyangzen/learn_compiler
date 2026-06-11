## `sources/llvm-project/clang/test/CodeGen/paren-list-agg-init.cpp`
Purpose: C++20 codegen regression test for parenthesized aggregate initialization across structs, bases, unions, arrays, references, and `new` expressions, using `FileCheck` to pin exact LLVM IR layout and initialization strategy. Important symbols are `A`..`G`, `U`, namespaces `gh61145`/`gh62266`/`gh61567`/`gh68198`, many `constexpr` globals, and `foo1`..`foo27`; dependencies include `-std=c++20`, x86_64 SysV ABI lowering, `__builtin_FUNCTION`, and memcpy/memset-based aggregate emission. Integration role: it exercises Clang’s aggregate-init lowering, constant emission, and ABI return conventions; risks are high brittleness to IR shape and a visible snippet inconsistency where `SameAsChar` references `IsInt<T>()` although only `IsChar` is shown.

## `sources/llvm-project/clang/test/CodeGen/partial-reinitialization1.c`
Purpose: verifies C designated-initializer “partial reinitialization” semantics for nested structs, arrays, and wide-character arrays by checking final global initializers. Important symbols are `P1`..`P5`, globals `l1`, `l1a`, `l2`, `l3`, `l4`, `l5`, and the nested `Q*`/`R*` structs; configuration is plain `clang_cc1 -emit-llvm` with `FileCheck`. Integration role: protects CodeGen’s constant initializer merging rules after multiple overlapping initializer passes; risk is semantic subtlety around whole-subobject replacement versus element overwrite.

## `sources/llvm-project/clang/test/CodeGen/partial-reinitialization2.c`
Purpose: tests runtime lowering for partial reinitialization when aggregates are initialized from globals or function returns and then selectively overwritten. Important symbols are `g1`/`g2`/`g3`, wrapper structs/unions (`LP1`, `LP2`, `LP2P2`, `UP2`, `LLP3`), helper functions `get235`, `get456789`, `get123`, and `test1`..`test6`; dependencies are memcpy/memset IR patterns and aggregate return ABI. Integration role: catches miscompiles in staged initialization of locals from copied aggregates; risk is strong coupling to exact memcpy/store sequencing.

## `sources/llvm-project/clang/test/CodeGen/pascal-string.c`
Purpose: minimal front-end/codegen test for `-fpascal-strings`, checking that `"\pHello"` lowers to a string with length byte `05`. Important symbol is static local `s[256]` returned by `Foo`; dependency is the Pascal-string language mode. Integration role: validates literal parsing and constant emission rather than runtime behavior; risk is small but target-independent textual brittleness through `grep`.

## `sources/llvm-project/clang/test/CodeGen/pascal-wchar-string.c`
Purpose: validates Pascal-string handling for narrow and wide strings, plus a `wchar_t` signedness regression under `-fwchar-type=short -fno-signed-wchar`. Important symbols are `st`, `wt`, `wt1`, `wt2`, `main`, and `test2`; dependencies include `abort`, `UInt16`/`UniChar`, and exact IR arrays for wide literals. Integration role: covers front-end literal formation and target type properties; risk is that it mixes runtime assertions with IR checks, so failures can come from either parsing or lowering.

## `sources/llvm-project/clang/test/CodeGen/pass-by-value-noalias.c`
Purpose: checks the effect of `-fpass-by-value-is-noalias` on IR parameter attributes for large-by-value aggregates on AArch64 iOS. Important symbol is `struct Foo` and function `take(struct Foo)`; the key dependency is ABI lowering deciding the struct is passed indirectly. Integration role: protects an optimization-facing contract (`noalias` on by-value indirect parameters); risk is target/ABI sensitivity if indirect passing rules change.

## `sources/llvm-project/clang/test/CodeGen/pass-object-size.c`
Purpose: comprehensive regression suite for `pass_object_size` / `pass_dynamic_object_size` attributes, overload resolution, propagated size arguments, indirect calls, inline asm aliases, address spaces, statement expressions, and variadics. Important symbols are macros `PS`/`PDS`, `ObjectSize*`, `DynamicObjectSize*`, `NoViableOverload*`, `Indirect*`, `AsmObjectSize*`, `DifferingObjectSize*`, and `test1`..`test18`; dependencies include `__builtin_object_size`, `__builtin_dynamic_object_size`, `llvm.objectsize`, overloadable functions, and target-specific pointer address spaces. Integration role: this is a broad contract test for front-end semantic selection plus CodeGen argument synthesis; risk is very high brittleness because it locks exact call signatures and where `llvm.objectsize` should or should not appear.

## `sources/llvm-project/clang/test/CodeGen/pass-plugins.c`
Purpose: verifies `-fpass-plugin` wiring into LLVM’s pass pipeline by checking plugin output with and without the plugin-specific `-mllvm -wave-goodbye` flag. Important symbol is trivial function `f`; dependencies are example LLVM plugin `Bye`, plugin support, and non-Windows/non-AIX environments. Integration role: this is a driver-to-pass-manager integration test; risk is environmental dependency on example plugins rather than source semantics.

## `sources/llvm-project/clang/test/CodeGen/patchable-function-entry-section.c`
Purpose: tests emission of LLVM function attributes for `patchable_function_entry`, including section selection from source attributes versus command-line defaults. Important symbols are `f0`, `f00`, `f2`, `f20`, `f44`, `f52`, `f`; dependencies are target triple differences, `-fpatchable-function-entry`, and `-fpatchable-function-entry-section`. Integration role: it validates attribute lowering, not machine code patch stubs; risk is that it encodes subtle precedence rules between per-function attributes and defaults.

## `sources/llvm-project/clang/test/CodeGen/patchable-function-entry.c`
Purpose: companion test for `patchable_function_entry` and `-fms-hotpatch`, checking the core IR attributes without section handling. Important symbols are the same family of functions plus `f20decl`; dependencies are AArch64/x86_64 lowering and Windows hotpatch mode. Integration role: ensures source attributes map to LLVM `patchable-function-entry`, `patchable-function-prefix`, or `patchable-function` metadata correctly; risk is target- and option-specific attribute policy drift.

## `sources/llvm-project/clang/test/CodeGen/pch-dllexport.cpp`
Purpose: tests how `dllexport` inline functions, template instantiations, and exported members behave when compiled through PCH, including the “building PCH with object” mode. Important symbols are inline functions `foo`, `baz`, `quux`, `referencedNonExported`, struct `S::bar`, template families, `variableTemplate`, and `pr38934::S<int>`; dependencies are Win32 MS ABI mangling, PCH reuse modes, optimization level, and `available_externally` semantics. Integration role: this is a front-end/PCH emission correctness test for exported definitions and reuse policy; risk is high because it mixes template instantiation timing, linkage, and PCH object-mode behavior.

## `sources/llvm-project/clang/test/CodeGen/personality.c`
Purpose: verifies which exception personality function Clang emits for blocks and SEH constructs under different targets and exception models. Important symbols are `f`, optionally `h`, and externals `g`/`i`; dependencies include `-fexceptions`, `-fblocks`, `-exception-model=*`, `__SEH_EXCEPTIONS__`, and Windows/MSVC versus GNU targets. Integration role: it ensures EH personality selection is correct at module/function level; risk is target-matrix fragility and overlapping platform conventions.

## `sources/llvm-project/clang/test/CodeGen/pgo-cold-function-coverage.c`
Purpose: checks `-fprofile-generate-cold-function-coverage` interaction with sample-profile input, especially that only uncovered/cold functions get counters while profile filename is rewritten to the requested directory. Important symbols are `foo`, `bar`, and the split-file embedded profile; dependencies are sample profile parsing and IRPGO runtime globals. Integration role: covers policy around selectively instrumenting cold functions; risk is that small pass-order or profile interpretation changes alter which function gets `__profc_*`.

## `sources/llvm-project/clang/test/CodeGen/pgo-instrumentation.c`
Purpose: pass-manager smoke test proving that the correct PGO passes run or do not run for LLVM-style versus Clang-style instrumentation/use modes. There are no meaningful program symbols beyond the empty TU; dependencies are `-fdebug-pass-manager`, `llvm-profdata`, and `-fprofile-instrument{,-use}` mode selection. Integration role: validates driver/pipeline configuration rather than code generation shape; risk is renaming or restructuring of pass-manager diagnostics.

## `sources/llvm-project/clang/test/CodeGen/pgo-sample-preparation.c`
Purpose: guards sample-PGO preparation pipeline quality by ensuring optimization keeps a comparison in a form suitable for profile application (`a < 255`, not widened into `mul < 65280`). Important symbols are `foo`, loop-local `a`, and `bar`; dependencies are `-O2` plus sample profile use. Integration role: this is really a pass-order regression test (`simplifycfg`, `sroa`, `instcombine`) expressed through final IR shape; risk is sensitivity to optimizer canonicalization.

## `sources/llvm-project/clang/test/CodeGen/pgo-sample-thinlto-summary.c`
Purpose: checks that sample-PGO-specific transforms like indirect call promotion and loop unrolling run during normal compilation but are skipped under ThinLTO compile-only mode, and that this affects inlining. Important symbols are `foo`, `bar`, `baz`, and global `g`; dependencies are `-fdebug-pass-manager`, sample profiles, and `-flto=thin`. Integration role: protects ThinLTO summary-generation pipeline boundaries; risk is pass-pipeline evolution changing exactly where optimizations are deferred.

## `sources/llvm-project/clang/test/CodeGen/pgo-sample.c`
Purpose: tiny pass-manager test for sample PGO, checking that `SimplifyCFGPass` and `SampleProfileLoaderPass` appear. Important symbol is `func`; dependency is `-fprofile-sample-use`. Integration role: confirms sample-profile pipeline hookup, with minimal semantic surface; risk is only pass-name/pipeline churn.

## `sources/llvm-project/clang/test/CodeGen/piclevels.c`
Purpose: validates `PIC Level` and `PIE Level` module flags emitted from `-pic-level` and `-pic-is-pie`. There are no meaningful functions; dependencies are module flag emission and driver options. Integration role: protects IR metadata used later by backends/linkers; risk is low and entirely option-policy based.

## `sources/llvm-project/clang/test/CodeGen/pointer-arithmetic-align.c`
Purpose: checks that constant-offset pointer arithmetic into a struct field preserves derived alignment in emitted stores, while variable offsets degrade alignment to 1. Important symbol is `struct a` with `uint64_t b` and `block[16]`, plus functions `ptradd_*`, `ptrsub_4`, and `neg_ptradd_var_index`; dependencies are `-O1`, GEP folding, and TBAA metadata. Integration role: this protects alias/alignment reasoning in CodeGen before optimization; risk is brittleness to optimizer canonicalization of GEPs and attributes like `initializes`.

## `sources/llvm-project/clang/test/CodeGen/pointer-arithmetic.c`
Purpose: syntax/codegen smoke test for pointer subtraction and GNU void-pointer/function-pointer arithmetic extensions. Important symbols are `f0`..`f8_1`, typedefs `Int` and `FP`; dependencies are `-Wno-int-conversions` and GNU extension semantics. Integration role: ensures Clang accepts and lowers these forms without front-end regressions; risk is mostly extension-policy changes.

## `sources/llvm-project/clang/test/CodeGen/pointer-cmp-type.c`
Purpose: verifies that pointer comparison lowers to an unsigned integer comparison (`icmp ult`). Important symbol is `a(char*, char*)`; dependency is plain LLVM IR emission. Integration role: protects a basic semantic lowering choice for relational pointer comparisons; risk is very low.

## `sources/llvm-project/clang/test/CodeGen/pointer-overflow.c`
Purpose: tests that `-fwrapv-pointer` disables `inbounds`/`nuw` on GEPs for pointer increments and struct-member access, while other overflow flags do not. Important symbols are global `P`, struct `S`, and functions `test`, `test_struct`, `test_struct_bitfield`; dependencies are Darwin target and pointer-overflow mode flags. Integration role: this safeguards UB-contract lowering around pointer arithmetic; risk is target-independent but tightly coupled to exact GEP flags.

## `sources/llvm-project/clang/test/CodeGen/pointer-signext.c`
Purpose: regression for Windows x64 pointer arithmetic in the `CR` macro, ensuring no accidental sign-extension from 32-bit `long` semantics pollutes pointer math. Important symbols are `LIST_ENTRY`, `MEMORY_MAP`, macro `CR`, and `test`; dependencies are Win64 data model and IR integer-width operations. Integration role: protects a common container-of pattern from ABI/data-model bugs; risk is low but platform-specific.

## `sources/llvm-project/clang/test/CodeGen/pointer-to-int.c`
Purpose: acceptance test for pointer-to-int conversion and array-to-int decay under `-Wno-int-conversion`. Important symbols are `test(void*)` and `test2`; dependency is permissive diagnostic mode. Integration role: minimal front-end/codegen coverage for invalid-but-accepted conversions under warning suppression; risk is negligible.

## `sources/llvm-project/clang/test/CodeGen/ppc-vec_ct-truncate.c`
Purpose: PowerPC/AltiVec codegen test for vector convert-and-scale builtins such as `vec_cts`, `vec_ctu`, `vec_ctul`, `vec_ctsl`, `vec_ctf`, and `vec_ctd`, especially truncating large scale immediates. Important symbols are vector globals `a1`, `vf1`, `vsi1`, result globals, and `test`; dependencies are Altivec/VSX headers, target CPU features, and platform variants including XL compatibility mode. Integration role: validates builtin-to-intrinsic mapping and scale-immediate handling; risk is backend intrinsic naming and target feature sensitivity.

## `sources/llvm-project/clang/test/CodeGen/ppc64-float-abi-attr.c`
Purpose: verifies emission of the `float-abi` module flag on PowerPC64 depending on long-double mode. Important symbols are optional `foo(long double, long double)` and `bar`; dependencies are `-mabi=ieeelongdouble`, `-mlong-double-64`, and preprocessor `NOLDBL`. Integration role: protects module-level ABI metadata required by downstream tools; risk is low but tied to target option semantics.

## `sources/llvm-project/clang/test/CodeGen/pr12251.c`
Purpose: regression ensuring relaxed aliasing does not cause enum loads to gain an invalid `range` metadata annotation when negative enumerators exist. Important symbol is `g1(enum e1*)`; dependency is `-relaxed-aliasing` on Darwin. Integration role: protects IR metadata correctness, which can otherwise enable wrong optimizations; risk is subtle because the bug is invisible except through metadata.

## `sources/llvm-project/clang/test/CodeGen/pr13168.c`
Purpose: tiny regression for calling a function-pointer variable of variadic type (`_MD_Open64`). Important symbols are typedef `_MD_Open64`, global `_open64`, and `PR_OpenFile`; dependency is variadic function-call lowering. Integration role: catches a previously broken call emission path; risk is low.

## `sources/llvm-project/clang/test/CodeGen/pr19841.cpp`
Purpose: regression for conditional operator type unification where one arm is a static array member and the other is a flexible member-like array field, ensuring PHI typing is correct. Important symbols are `Common::A`, `B`, `C`, enum `RenderMode`, static `A::b`, and constructor `A::A()`. Integration role: protects C++ lvalue-to-pointer conversion and PHI generation in CodeGen; risk is subtle and specific to mixed array-expression branches.

## `sources/llvm-project/clang/test/CodeGen/pr23258.c`
Purpose: checks that `-mskip-rax-setup` sets the `SkipRaxSetup` module flag. Important symbol is trivial `f`; dependency is x86_64 codegen option handling. Integration role: module metadata smoke test for backend behavior toggling; risk is low.

## `sources/llvm-project/clang/test/CodeGen/pr2394.c`
Purpose: verifies loading a packed 24-bit bitfield as `i24` in LLVM IR. Important symbols are packed struct `x` and accessor `a`; dependency is i386 Darwin target layout. Integration role: catches unusual integer-width and packed-layout lowering bugs; risk is target/data-layout sensitivity.

## `sources/llvm-project/clang/test/CodeGen/pr25786.c`
Purpose: regression for combined `regparm` and `stdcall` attributes, showing they are honored on i386 but ignored/normalized on x86_64. Important symbols are function pointer `pf` and function `foo`; dependencies are target triple differences in calling convention support. Integration role: protects attribute lowering and diagnostic-free normalization; risk is ABI-specific behavior drift.

## `sources/llvm-project/clang/test/CodeGen/pr34021.c`
Purpose: tests empty MS inline asm interaction with vector return values on x86 and x64, especially preserving the right IR scaffolding and constraints. Important symbol is `rep` returning `v4si`; dependencies are `-fms-extensions`, x86 targets, vector types, and inline asm lowering. Integration role: guards backend ABI glue for opaque asm plus vector returns; risk is very target-specific.

## `sources/llvm-project/clang/test/CodeGen/pr3518.c`
Purpose: regression ensuring nested compound literals in global initializers are emitted as internal globals instead of left uninitialized/external. Important symbols are structs `A`, `B`, `C`, global `e`, and runtime verifier `main`; dependencies include both normal and experimental constant interpreter paths. Integration role: protects constant initializer materialization in the front end; risk is mostly around storage duration and compound literal uniquing.

## `sources/llvm-project/clang/test/CodeGen/pr3997.c`
Purpose: checks that `-mregparm 3` becomes the `NumRegisterParameters` module flag even when both builtin and declared `memcpy` are used. Important symbols are `use_builtin_memcpy` and `use_memcpy`; dependency is i386 Linux `-mregparm 3`. Integration role: module-metadata regression, not function-body semantics; risk is low.

## `sources/llvm-project/clang/test/CodeGen/pr41027.c`
Purpose: regression for `__builtin_constant_p`-driven inline asm constraint selection, ensuring a constant port chooses `"n"` and yields the expected `outl` asm form. Important symbols are `pr41027` and `f`; dependencies are x86_64 codegen, inline asm constraints, and compile-time constant propagation. Integration role: protects front-end constraint selection before asm lowering; risk is optimizer/canonicalization sensitivity.

## `sources/llvm-project/clang/test/CodeGen/pr4349.c`
Purpose: verifies address constant folding through nested union/struct member designators in global initializers. Important symbols are union `reg`, struct `cpu`, global `cpu`, struct `svar`, and arrays `svars1`..`svars4`; dependency is global constant GEP emission. Integration role: catches offset-calculation bugs in constant lvalue evaluation; risk is subtle around union layout and byte offsets.

## `sources/llvm-project/clang/test/CodeGen/pr45476.cpp`
Purpose: regression for `_Atomic struct` assignment codegen, ensuring Clang terminates and emits either native atomic store or libcalls depending on target capabilities. Important symbols are `s3`, atomic global `a`, and `foo`; dependencies are Thumbv6M versus Armv8 targets and atomic lowering strategy. Integration role: prevents an infinite-loop bug in atomic aggregate lowering; risk is target-feature dependent.

## `sources/llvm-project/clang/test/CodeGen/pr52382.c`
Purpose: AddressSanitizer regression ensuring loads into the redzone/padding area after a global are still instrumented, not treated as in-bounds due to rounded allocation size. Important symbols are `global_array` and `main`; dependency is `-fsanitize=address`. Integration role: protects sanitizer instrumentation correctness against global layout padding; risk is high-impact for diagnostics but localized.

## `sources/llvm-project/clang/test/CodeGen/pr53127.cpp`
Purpose: verifies conditional expressions containing various builtins (`trap`, `debugtrap`, `assume`, `va_start`, `va_copy`, `prefetch`, `unwind_init`, `operator delete`) lower correctly and only on taken branches. Important symbols are `e()`, `operator delete`, and `f(int*, ...)`; dependencies are builtin intrinsic mappings and varargs IR. Integration role: broad regression for builtin statement/codegen sequencing in conditional contexts; risk is IR-shape brittleness due to many control-flow checkpoints.

## `sources/llvm-project/clang/test/CodeGen/pr5406.c`
Purpose: checks ABI passing of a 3-byte struct through variadic arguments on ARM Darwin, expecting it to be widened/carried as a single `[1 x i32]` value. Important symbols are `A0`, `foo(int, ...)`, and `main`; dependency is ARM ABI varargs lowering. Integration role: protects small-aggregate varargs classification; risk is highly target-ABI specific.

## `sources/llvm-project/clang/test/CodeGen/pr87758.c`
Purpose: regression for `#pragma float_control(precise, on/off)` and fast-math interactions, ensuring “fast” flags or intrinsic selection apply to libm/builtin calls correctly. Important symbols are `sqrtf`, `powf`, `fmaf`, `rindex`, and functions `fp_precise_off_libm_calls` / `fp_precise_on_libm_calls`; dependencies are default, precise, and `-ffast-math` modes. Integration role: protects floating-point semantic propagation through call emission; risk is subtle because behavior differs between direct libcalls and LLVM intrinsics.

## `sources/llvm-project/clang/test/CodeGen/pr9614.c`
Purpose: verifies inline wrappers around `__asm`-renamed externs and builtin-based GNU inline functions still lower to calls to the aliased external symbols or LLVM intrinsics as expected. Important symbols are `foo_alias`/`foo`, `abs_alias`/`abs`, `strrchr_foo`, `prefetch`, `memchr`, and `f`; dependencies are GNU inline semantics and builtin folding. Integration role: covers interaction of asm labels, inlining, and builtin substitution; risk is semantic mixing between user-declared aliases and builtin recognition.

## `sources/llvm-project/clang/test/CodeGen/pragma-comment.c`
Purpose: checks MSVC-style `#pragma comment(lib|linker, ...)` lowering to `llvm.linker.options` on Windows and to `llvm.dependent-libraries` on ELF-like targets, with correct quoting behavior. Important symbols are only pragma payloads and macro `BAR`; dependencies are target triple and `-fms-extensions`. Integration role: metadata emission test bridging preprocessor pragmas to linker-facing IR metadata; risk is platform-policy dependent, not runtime.

## `sources/llvm-project/clang/test/CodeGen/pragma-cx-limited-range.c`
Purpose: exhaustively checks `_Complex float` multiply/divide lowering under `#pragma STDC CX_LIMITED_RANGE` and different `-complex-range` modes (`basic`, `improved`, `promoted`, `full`). Important symbols are `pragma_on_*`, `pragma_off_*`, and `pragma_default_*`; dependencies are compiler complex-arithmetic expansion routines such as `__mulsc3`/`__divsc3`. Integration role: this is a semantic lowering matrix for complex math accuracy/performance modes; risk is high because it locks exact expansion strategy per mode.

## `sources/llvm-project/clang/test/CodeGen/pragma-detect_mismatch.c`
Purpose: validates MSVC-style `#pragma detect_mismatch` emission into `llvm.linker.options` and suppression on non-Windows AMDGCN. Important inputs are pragma strings `"test"`/`"test2"` and macro `BAR`; dependency is `-fms-extensions`. Integration role: metadata plumbing test from pragmas to linker options; risk is low and target-policy based.

## `sources/llvm-project/clang/test/CodeGen/pragma-do-while.cpp`
Purpose: ensures loop metadata from `#pragma unroll 4` on a `do { } while` attaches only to the backedge branch, not elsewhere. Important symbol is `test(int[], int)`; dependency is C++ IR loop structure and `llvm.loop` metadata emission. Integration role: protects optimizer-facing metadata placement for non-canonical loop syntax; risk is mainly CFG-shape brittleness.

## `sources/llvm-project/clang/test/CodeGen/pragma-export.c`
Purpose: tests z/OS `#pragma export` changing visibility/linkage of functions and variables declared before or after the pragma. Important symbols are `f0`, `f1`, `f2`, `t0`, globals `v0`, `v1`, `vd`, `local`, `l2`; dependencies are SystemZ z/OS target, `-fzos-extensions`, and default hidden visibility. Integration role: verifies pragma-driven symbol export policy in IR; risk is platform-specific and order-sensitive.

## `sources/llvm-project/clang/test/CodeGen/pragma-export.cpp`
Purpose: C++ companion to z/OS `#pragma export`, covering overloads, namespaces, `extern "C"`, and later declarations. Important symbols are `f0`, `f1`, overload sets `f2`/`f3`, namespace `N0`, `f2b`, `f10`, and globals `v0`/`v1`; dependencies are C++ name mangling and z/OS export semantics. Integration role: ensures export pragmas target the intended overloads or C symbols without disturbing hidden defaults elsewhere; risk is overload-resolution subtlety.

## `sources/llvm-project/clang/test/CodeGen/pragma-fenv_access.c`
Purpose: very broad test for `#pragma STDC FENV_ACCESS`, `#pragma STDC FENV_ROUND`, `#pragma clang fp exceptions`, and `#pragma float_control(except, ...)`, checking constrained FP intrinsic emission, rounding metadata, and exception modes. Important symbols are `func_00`..`func_25`, plus vector typedefs and convertvector cases; dependencies are `-fexperimental-strict-floating-point`, optional `-frounding-math`, and MS pragma compatibility mode. Integration role: this is a key semantic contract suite for floating-point environment state propagation; risk is high due to many nested-scope mode transitions and exact intrinsic metadata expectations.

## `sources/llvm-project/clang/test/CodeGen/pragma-fp-exc.cpp`
Purpose: focused regression for `#pragma clang fp exceptions(maytrap)` in C++, checking local override of default or strict exception behavior. Important symbol is `func_01`; dependencies are default versus `-ffp-exception-behavior=strict` and constrained FP IR. Integration role: protects scope-local exception-mode lowering; risk is low but metadata-specific.

## `sources/llvm-project/clang/test/CodeGen/pragma-ms-function.c`
Purpose: tests `#pragma function` disabling builtin expansion for selected libc names by attaching `no-builtin-*` function attributes. Important symbols are `foo1`, `foo2`, `foo3`, declarations of `bar`, `memset`, `memcpy`, and `size_t`; dependency is `-fms-extensions`. Integration role: ensures pragma state affects later function bodies only and at the right granularity; risk is attribute-policy drift.

## `sources/llvm-project/clang/test/CodeGen/pragma-msvc-optimize.c`
Purpose: checks `#pragma optimize("", off/on)` mapping to the `optnone` attribute on subsequent functions. Important symbols are `f0`..`f3`; dependency is `-O2` and MS extensions parsing. Integration role: this is simple pragma-state-to-IR-attribute plumbing; risk is low.

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-1.c`
Purpose: verifies nested `#pragma pack`, `push/pop`, and `#pragma align=packed` affect inner type layout exactly as expected. Important symbols are `ref`, `S`/`T`/`T2`, `S3`/`T3`/`T32`, `S4`/`T4`, globals `refs`, `ss`, `s3`, `s4`; dependency is Darwin x86_64 layout rules. Integration role: protects struct type construction across local pragma state changes; risk is layout-sensitive and easy to regress with parser/AST packing state.

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-2.c`
Purpose: checks packed layout when fields also have explicit `aligned(8)` attributes, across 32-bit and 64-bit Darwin. Important symbols are `s0`, `s1`, globals `a`, `b`; dependencies are target data layout and pack(4) interaction with field alignment. Integration role: ensures combined explicit alignment and packing rules are preserved in IR type layout; risk is ABI-specific.

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-3.c`
Purpose: verifies packed union layout with nested struct under `#pragma pack(push, 2)`. Important symbols are union `command`, nested struct `menu`, and global `c`; dependency is Darwin x86/x86_64 layout. Integration role: another layout regression around packed unions containing pointers; risk is low but target-layout specific.

## `sources/llvm-project/clang/test/CodeGen/pragma-visibility.c`
Purpose: checks `#pragma GCC visibility push/pop` interactions with definitions and explicit `visibility("default")` overrides. Important symbols are globals `x`, `y`, `z` and functions `f`, `g`; dependency is Darwin visibility lowering. Integration role: validates translation of pragma-scoped default visibility into IR linkage visibility; risk is order-sensitive but small.

## `sources/llvm-project/clang/test/CodeGen/pragma-weak.c`
Purpose: very broad regression suite for `#pragma weak`, covering plain weak declarations, weak aliases, duplicate pragmas, invalid targets, interaction with `__attribute__((weak))` / `alias`, function-local pragmas, and calling weak aliases. Important symbols include `weakvar`, `weakdef`, `foo`/`foo2`, `stutter*`, `mix*`, `both*`, `undecfunc*`, `SHA384Pad`, `PR14046e`, `PR16705a/b/c`, and many warning cases. Integration role: it protects front-end bookkeeping for weak symbols and alias emission under many declaration orders; risk is high because behavior depends on parser timing and alias resolution rules.

## `sources/llvm-project/clang/test/CodeGen/pre-ra-sched.c`
Purpose: driver smoke test that `-mllvm -pre-RA-sched=*` options are accepted rather than rejected by option parsing. There are no meaningful program symbols. Integration role: this is purely command-line plumbing into LLVM; risk is only option registration drift.

## `sources/llvm-project/clang/test/CodeGen/predefined-expr.c`
Purpose: checks emission of `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` strings for normal, `extern`, `__private_extern__`, captured-statement, and `static` functions. Important symbols are `plainFunction`, `externFunction`, `privateExternFunction`, `functionWithCapturedStmt`, `staticFunction`, and `main`; dependency is Itanium ABI string spelling plus `printf`. Integration role: validates front-end predefined-expression materialization and naming context handling; risk is exact string brittleness.

## `sources/llvm-project/clang/test/CodeGen/prefalign.c`
Purpose: tests `-fpreferred-function-alignment=16` lowering to `prefalign(16)` on a function. Important symbol is `f`; dependency is target-independent LLVM function attribute emission. Integration role: simple driver-to-IR attribute plumbing; risk is minimal.

## `sources/llvm-project/clang/test/CodeGen/prefetch-addr-spaces.c`
Purpose: verifies `__builtin_prefetch` chooses the correct intrinsic overload for a nonzero pointer address space. Important symbol is variadic function `f` taking `addrspace(1)` pointer `a`; dependency is address-space aware builtin lowering. Integration role: protects intrinsic selection for non-default address spaces; risk is low but backend-interface specific.

## `sources/llvm-project/clang/test/CodeGen/preserve-call-conv.c`
Purpose: checks source-level `preserve_most`, `preserve_all`, and `preserve_none` map to the correct LLVM calling conventions on supported targets. Important symbols are `foo`, `boo`, `bar`; dependencies are x86_64/arm64 Linux and Windows targets. Integration role: ABI-attribute lowering test for specialized calling conventions; risk is target-support differences, especially `preserve_none`.

## `sources/llvm-project/clang/test/CodeGen/print-pipeline-passes.c`
Purpose: smoke test for `-mllvm -print-pipeline-passes`, ensuring Clang forwards the request and prints a pass pipeline. Important symbol is trivial `Foo`; dependency is LLVM pass-manager diagnostics. Integration role: driver/debugging option test rather than semantic codegen; risk is diagnostic-format churn.

## `sources/llvm-project/clang/test/CodeGen/private-extern-redef.c`
Purpose: verifies how `__private_extern__` interacts with later definitions, tentative definitions, and ordinary declarations on Darwin. Important symbols are `I`..`P`, `foo`, and `bar`; dependency is hidden visibility/linkage lowering. Integration role: protects symbol linkage/visibility state across redeclarations; risk is declaration-order subtlety.

## `sources/llvm-project/clang/test/CodeGen/private-extern.c`
Purpose: minimal Darwin test that `__private_extern__` on extern/defined constants becomes hidden IR visibility. Important symbols are `g0`, `g1`, and `f0`; dependency is default visibility with private extern override. Integration role: simple linkage/visibility regression; risk is low.

## `sources/llvm-project/clang/test/CodeGen/profile-continuous.c`
Purpose: checks that `-fprofile-continuous` prefixes the profile filename with `%c` across LLVM IRPGO, CSIRPGO, and Clang PGO modes, respecting custom paths. Important symbol is `foo`; dependencies are profile instrumentation modes and runtime-counter-relocation option. Integration role: validates runtime profile-file naming policy in emitted globals; risk is option-policy dependent.

## `sources/llvm-project/clang/test/CodeGen/profile-filter-new.c`
Purpose: tests the newer profile-list format with per-section directives (`[llvm]`, `[csllvm]`) and actions like `skip`, `forbid`, `allow`, checking emitted `skipprofile`/`noprofile` annotations. Important symbols are `foo`, `bar`, `goo`; dependencies are `-fprofile-instrument=*` modes and temporary list files. Integration role: protects profile filtering policy and section scoping; risk is parser/policy evolution in list handling.

## `sources/llvm-project/clang/test/CodeGen/profile-filter.c`
Purpose: older profile-filter regression covering function-based, file-based, section-scoped, cold-coverage, and exclusion rules for both instrumentation and coverage mapping. Important symbols are global `i`, functions `test1`, `test2`, and embedded split-file list inputs; dependencies are `-fprofile-instrument=clang|llvm|sample-coldcov`, `-fcoverage-mapping`, and `-dump-coverage-mapping`. Integration role: validates filter semantics across multiple instrumentation subsystems; risk is high because it ties annotations, counter loads, and coverage dumps together.

## `sources/llvm-project/clang/test/CodeGen/profile-function-groups.c`
Purpose: checks `-fprofile-function-groups` and `-fprofile-selected-function-group` assign functions deterministically and mark non-selected functions `skipprofile`. Important symbols are `hoo`, `goo`, `boo`; dependency is function grouping in profile generation. Integration role: supports partitioned instrumentation workflows; risk is mostly around group hashing policy.

## `sources/llvm-project/clang/test/CodeGen/profile-sample-accurate.c`
Purpose: verifies `-fprofile-sample-accurate` adds the LLVM function attribute `"profile-sample-accurate"`. Important symbol is `foo`; dependency is sample-profile accuracy mode. Integration role: simple attribute-plumbing regression; risk is minimal.

## `sources/llvm-project/clang/test/CodeGen/promoted-complex-div.c`
Purpose: checks `-complex-range=promoted` expands complex division using wider precision where supported, and falls back to non-x87-safe algorithms with a diagnostic where excess precision is unavailable. Important symbols are `divd`, `divf`, typedef `a`, pointer `b`, and `DivideByComplexZero`; dependencies are target x87 support, Windows/non-Windows behavior, and promoted complex range. Integration role: protects both semantic diagnostics and numeric lowering strategy for complex division; risk is high because it depends on target FP capabilities and exact algorithm selection.

## `sources/llvm-project/clang/test/CodeGen/ps4-dllimport-dllexport.c`
Purpose: verifies `dllimport`/`dllexport` lowering on PS4/PS5 targets. Important symbols are `export_int`, `import_int`, `export_declared_function`, `export_implemented_function`, `import_function`, and `call_imported_function`; dependency is `-fdeclspec` and PS4/PS5 triples. Integration role: checks symbol attributes and call declarations for Sony platform Windows-like semantics; risk is platform-specific.

## `sources/llvm-project/clang/test/CodeGen/pseudo-probe-emit.c`
Purpose: checks `-fpseudo-probe-for-profiling` emits `llvm.pseudoprobe` intrinsics at function entry and control-flow points. Important symbols are `foo`, `bar`, `go`; dependency is debug info plus pseudo-probe instrumentation. Integration role: protects profiling/debug correlation instrumentation in IR; risk is CFG/location numbering brittleness.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-attributes.c`
Purpose: validates command-line pointer-authentication feature flags (`-fptrauth-calls`, `-fptrauth-returns`, `-fptrauth-auth-traps`, `-fptrauth-indirect-gotos`, jump-table hardening) becoming LLVM function attributes. Important symbol is `test`; dependencies are AArch64/iOS/Linux targets and feature flags. Integration role: option-to-IR-attribute plumbing for ptrauth/hardening features; risk is low but option-policy specific.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-init-fail.c`
Purpose: negative test showing some static initializers involving arithmetic on authenticated function pointers are still rejected. Important symbols are `f` and global `pf`; dependencies are `-fptrauth-calls` on arm64e/AArch64. Integration role: documents a current frontend/codegen limitation with a required diagnostic; risk is intentional incompleteness rather than a regression target.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-init.c`
Purpose: checks ptrauth-aware initialization of function-pointer values derived from arithmetic on `&f`, both for local variables and C++ globals initialized via constructors. Important symbols are `f`, `t1`, and in C++ mode `fp`; dependencies are `-fptrauth-calls`, `-fptrauth-intrinsics`, and C versus C++ static initialization rules. Integration role: protects constant-versus-dynamic initialization policy and correct use of `ptrauth(...)` constants; risk is language-mode dependent.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast-disc.c`
Purpose: tests ptrauth resigning when casting between data pointers and function pointers with function-pointer type discrimination enabled. Important symbols are `fptr_t`, globals `cptr`, `fptr`, `vptr`, and functions `test1`, `test2`, `test4`, `test5`; dependencies are `llvm.ptrauth.resign` and discriminator value `18983`. Integration role: covers lvalue cast semantics where the effective authentication domain changes; risk is subtle and highly ptrauth-specific.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-lvalue-cast.c`
Purpose: baseline version of the previous test without type discrimination, ensuring no extra resigning is inserted. Important symbols are `fptr_t`, `cptr`, `fptr`, `test1`, `test2`; dependency is ptrauth call-site annotation without discriminator rewriting. Integration role: confirms the zero-discriminator path stays simple; risk is low but serves as contrast coverage.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-type-discriminator-cast.c`
Purpose: exercises casts among function pointers, `void*`, integers, and C++ member-held function pointers under type discrimination, checking correct resigning between discriminator domains. Important symbols are `f`, `f2`, `fptr`, `opaque`, `uintptr`, C++ `ptr_member`/`pm`, and functions `test_cast_*`, `test_call_lvalue_cast`; dependencies are `llvm.ptrauth.resign` and discriminator constants like `2712` and `18983`. Integration role: this is a central semantic test for type-based ptrauth conversions; risk is high because it depends on exact discriminator policy and null-handling CFG.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-type-discriminator.c`
Purpose: foundational ptrauth type-discrimination test for constants, globals, K&R functions, redeclarations, calls, function returns, incomplete return types, and builtin signing constants. Important symbols include `f`, `f2`, `fnptr`, `opaque`, `uintptr`, many global initializers (`test_constant_cast`, `test_opaque`, `fptr1`..`fptr4`), and functions `test_call`, `test_function_pointer`, `use_while_*`, `test_knr`, `test_redeclaration`, `test_redecl_knr`; dependencies are C/C++ mode, PCH reuse, and ptrauth discriminators. Integration role: it defines the broad expected behavior of type-based function pointer authentication across language corners; risk is very high but necessary for ABI stability.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function.c`
Purpose: basic ptrauth-calls lowering test for direct calls, indirect calls through function-returning pointers, and inline builtin-like function definitions. Important symbols are `test_call`, `test_direct_call`, `test_indirect_call`, `abort`, `test_direct_builtin_call`, inline `memcpy`, and `test_memcpy_inline`; dependencies are ptrauth call operand bundles. Integration role: baseline correctness check for authenticated calls without extra type-discrimination complexity; risk is low.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-in-c-struct.c`
Purpose: extensive test for `__ptrauth`-qualified pointers inside C structs, including copy/move constructors/assignments synthesized for address-discriminated members, by-value passing, return, arrays, nested structs, and blocks/byref captures. Important symbols are macros `AQ1_50`, `AQ2_30`, `IQ`, structs `SA`, `SA2`, `SI`, nested wrappers, `getSA`, `calleeSA`, `g0`, and many `test_*` functions; dependencies include Blocks, helper thunks like `__copy_constructor_*`, and ptrauth blend/resign/auth intrinsics. Integration role: this is the structural-data counterpart to function-pointer tests, proving that aggregates carrying signed pointers are copied and moved with re-signing rather than raw memcpy where needed; risk is extremely high due to generated helper naming and slot-sensitive discrimination.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-init-fini.c`
Purpose: tests whether constructors/destructors in `llvm.global_ctors` / `llvm.global_dtors` are emitted as signed or plain pointers depending on `-fptrauth-init-fini` and address-discrimination mode. Important symbols are global `x`, constructor `foo`, destructor `bar`, and `main`; dependencies are AArch64 ELF with `+pauth`. Integration role: validates module-level init/fini table signing policy; risk is low but ABI/security relevant.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsic-sign-constant.c`
Purpose: checks constant and runtime use of `__builtin_ptrauth_sign_constant`, including plain discriminator values and blended address discriminators. Important symbols are `external`, globals `ptr1`..`ptr5`, and `test_sign_constant_code`; dependency is ptrauth constant expression lowering. Integration role: covers one of the core front-end builtins used to form signed relocatable constants; risk is low but important for global initializer correctness.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-intrinsics.c`
Purpose: verifies direct lowering of ptrauth builtins to LLVM intrinsics: `auth`, `strip`, `sign_unauthenticated`, `auth_and_resign`, `auth_load_relative_and_sign`, `blend_discriminator`, `sign_generic_data`, and `string_discriminator`. Important symbols are globals `fnptr`, `int_discriminator`, `ptr_discriminator`, `signature`, and `test_*` functions; dependencies are ptrauth intrinsic support and target availability. Integration role: foundational builtin-to-intrinsic mapping test; risk is mainly intrinsic signature churn.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-module-flags.c`
Purpose: checks ptrauth-related module flags, specifically `ptrauth-elf-got` and `ptrauth-sign-personality`, and confirms absence without enabling flags. There are no meaningful program symbols. Integration role: module metadata smoke test for ptrauth options; risk is low.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-blocks.c`
Purpose: validates capture, copy-helper, and byref-helper behavior for `__ptrauth`-qualified pointers inside Blocks, distinguishing address-discriminated and non-address-discriminated cases. Important symbols are `struct A`, `createA`, `use_block`, and four `test_block_*` functions; dependencies are Blocks runtime lowering and ptrauth resign/auth intrinsics. Integration role: protects correct slot-sensitive re-signing when pointers move into block storage or byref forwarding structures; risk is high because helper flags, layouts, and slot addresses all matter.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-const-init.c`
Purpose: checks constant initializers for `__ptrauth`-qualified data and function pointers, including arrays and structs with address-discriminated and non-discriminated slots. Important symbols are `external_int`, `external_function`, globals `g1`..`g4`, `ga`, `gs1`, `gs2`, `f1`, `f2`, `fa`, `fs1`, `fs2`; dependency is ptrauth constant syntax in global initializers. Integration role: ensures Clang can materialize correct `ptrauth(...)` constants for static storage; risk is slot-address calculation accuracy.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-function.c`
Purpose: tests assignments to and from explicitly `__ptrauth`-qualified function-pointer variables, plus C++ reference-to-qualified-pointer initialization and calls. Important symbols are `fptr`, `f2ptr_42_discm`, `f`, `f_const_ptr`, and in C++ `get_fptr`, `f_const_ptr2`, `f_ref`; dependencies are ptrauth type discrimination, `llvm.ptrauth.resign`, and C++ global initialization. Integration role: protects user-visible qualified function-pointer semantics distinct from implicit function-type discrimination; risk is moderate-to-high due to multi-step resigning.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-loadstore.c`
Purpose: exhaustive load/store/resign/auth matrix for `__ptrauth`-qualified data pointers and function pointers, with and without address discrimination, same/different discriminators, and calls through converted values. Important symbols are qualifier macros (`IQ`, `AQ`, `DIFF_*`, `ZERO_*`), globals `global_upi`/`global_iqpi`/`global_aqpi` and function-pointer analogues, `use_upi`, `use_upf`, plus many `test_store_*` and `test_load_*` functions. Integration role: this is the operational semantics test for reading, writing, converting, and using qualified pointers in ordinary code; risk is extremely high because every path depends on exact auth/resign policy and null-branch shaping.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-restricted-intptr-qualifier.c`
Purpose: extends ptrauth qualifiers to integer pointer-sized storage (`__INTPTR_TYPE__` / `__UINTPTR_TYPE__`), checking initialization, reads, writes, struct fields, arrays, and resigning across differently discriminated slots. Important symbols are globals `g1`, `g2`, `g3`, `ga`, structs `A`, `B`, globals `gs1`, `gs2`, and functions `test_read_globals`, `test_write_globals`, `test_set_*`, `test_get_*`, `test_resign`, `other_test`; dependencies are integer-based `llvm.ptrauth.auth/sign/blend` lowering. Integration role: protects a less common but ABI-relevant extension where signed pointers are stored as integers rather than pointer-typed fields; risk is high due to mixed integer/pointer semantics.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-ubsan-vptr.cpp`
Purpose: regression ensuring UBSan vptr checks on arm64e/AArch64 do not introduce unnecessary ptrauth auth/strip operations around virtual dispatch or `dynamic_cast`. Important symbols are polymorphic classes `S`, `T`, and functions `foo1`, `foo2`; dependencies are `-fsanitize=vptr` and virtual-call lowering. Integration role: guards sanitizer integration with authenticated C++ ABI objects; risk is subtle because both UBSan and ptrauth manipulate vptr-related code paths.

## `sources/llvm-project/clang/test/CodeGen/ptrauth-weak_import.c`
Purpose: verifies that checking a weak-imported function pointer for null and calling it works with ptrauth-wrapped references. Important symbols are weak-import `foo` and function `bar`; dependency is weak-import symbol lowering on ptrauth-enabled targets. Integration role: protects nullable weak references in the presence of authenticated function pointers; risk is low but ABI-sensitive.

## `sources/llvm-project/clang/test/CodeGen/push-hidden-visibility-subclass.cpp`
Purpose: checks that `#pragma GCC visibility push(hidden)` causes the subclass vtable symbol to be hidden. Important symbols are abstract `Base`, derived `Child`, and `test`; dependency is C++ ABI vtable emission and visibility propagation. Integration role: ensures hidden visibility affects implicitly emitted RTTI/vtable artifacts, not just functions; risk is C++ ABI detail sensitivity.

## `sources/llvm-project/clang/test/CodeGen/rdpru-builtins.c`
Purpose: verifies x86 `rdpru` builtin wrappers and direct builtin calls lower to `llvm.x86.rdpru` with correct register IDs. Important symbols are `test_rdpru`, `test_mperf`, `test_aperf`, and `test_direct_calls_to_builtin_rdpru`; dependencies are `<x86intrin.h>`, `+rdpru` or `znver2`. Integration role: builtin-to-intrinsic mapping test for a target-specific instruction family; risk is low.

## `sources/llvm-project/clang/test/CodeGen/redeclare-function-addrspace.c`
Purpose: checks that redeclarations of AVR functions in nonzero function address spaces remain callable despite changing prototypes. Important symbols are `g`, `bar`, and `foo`; dependencies are AVR target, function `addrspace(1)`, and old-style declarations. Integration role: protects cross-declaration type reconciliation when function pointers/live functions are not in address space 0; risk is target-specific and front-end type-system subtlety.

## `sources/llvm-project/clang/test/CodeGen/redef-ext-inline.c`
Purpose: basic GNU89 test for redefining an `extern inline` function with a later non-inline definition. Important symbols are `f1` and `f3`; dependency is `-std=gnu89` inline semantics. Integration role: catches linkage/definition handling for legacy C inline rules; risk is low but standards-mode sensitive.

## `sources/llvm-project/clang/test/CodeGen/redefine_extname.c`
Purpose: tests Solaris `#pragma redefine_extname` on functions, variables, deferred redefinition with local name shadowing, static functions, and even builtin-declared `memcpy`. Important symbols are pragmas for `fake`/`real`, `name`/`alias`, `foo`/`bar`, `foo_static`, `test_memcpy`; dependency is Solaris triple and pragma support. Integration role: protects external symbol renaming logic and its scope limits; risk is declaration-order sensitive and can easily affect mangling/linkage.


