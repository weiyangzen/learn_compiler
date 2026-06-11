## `sources/llvm-project/clang/test/CodeCompletion/self-inits.cpp`
Purpose: regression for code completion inside a self-initialization context. Important detail is `foo` at global scope plus a `RUN` line that completes at column 11 and `CC1-NOT: foo`; integration is Clang cc1 + FileCheck; risk is accidental self-reference leakage in completion results.

## `sources/llvm-project/clang/test/CodeCompletion/signatures-crash.cpp`
Purpose: ensure overload-signature completion on member calls does not crash for normal member access or explicit pr-values. Key symbols are `map::find(int)` and `map::find()` with checks for `OVERLOAD: [#void#]find(<#int#>)`; dependency is cc1 code-completion formatting; study point is completion location sensitivity on `m->find` vs `(m+0)->find`.

## `sources/llvm-project/clang/test/CodeCompletion/skip-auto-funcs.cpp`
Purpose: tests which function bodies are skipped during completion-mode parsing, using warnings as observability. Important configurations are `-std=c++14`, multiple `auto`/`decltype(auto)` return forms, and `CHECK`/`CHECK-NOT` lines on assignment-in-condition warnings; integration role is parser behavior under code completion; risk is body-skipping heuristics changing diagnostics or completion visibility.

## `sources/llvm-project/clang/test/CodeCompletion/some_struct.h`
Purpose: tiny header fixture for completion tests. Only symbol is `struct X { int m; };`; integration role is reusable included state for other tests; risk is minimal.

## `sources/llvm-project/clang/test/CodeCompletion/source-loc-zero.cpp`
Purpose: regression for rejecting invalid 0-based completion coordinates. Key config is two failing `-code-completion-at` invocations with line `0` and column `0`, plus checked diagnostic text; integration is command-line validation in cc1; study note is Clang’s completion locations are strictly 1-based.

## `sources/llvm-project/clang/test/CodeCompletion/stdin.c`
Purpose: verifies code completion works when source comes from stdin (`-`). Important configuration is `-code-completion-at=-:4:6` and expected enum-tag suggestions `X` and `Y`; dependency is cc1 stdin path handling; risk is path/source-location plumbing drift.

## `sources/llvm-project/clang/test/CodeCompletion/tag.c`
Purpose: checks tag-name completion in C with shadowing present. Important symbols are global `enum X`, `enum Y`, `struct Z`, `void X(void)`, and a local `enum X`; integration role is namespace/tag lookup during anonymous enum completion; risk is confusion between ordinary names and tag names.

## `sources/llvm-project/clang/test/CodeCompletion/tag.cpp`
Purpose: C++ tag completion regression across classes, namespaces, template declarations, and using-declarations. Important symbols include `X`, `Y`, `N::Z`, `M::A`, and local namespace reopening; study note is the duplicated `Y` is explicitly documented as an existing annoyance, so the test preserves current behavior as well as useful qualified namespace entries.

## `sources/llvm-project/clang/test/CodeCompletion/template-signature.cpp`
Purpose: exercises how template argument lists and overload signatures are rendered in completion results. Key symbols are overloaded function templates, variable template `n`, template-template parameter `Collection`, and multiple `OPENING_PAREN_LOC` / `OVERLOAD` checks; integration is signature printing rather than semantic correctness alone; risk is regressions in placeholder elision, defaulted template args, or non-type parameter formatting.

## `sources/llvm-project/clang/test/CodeCompletion/templates.cpp`
Purpose: checks completion with class templates, inherited members, and template-partial-specialization constructors. Important symbols are `std::allocator`, `std::vector`, inherited `in_base`, and `X<T*> { X(double); }`; study note is that constructor completion should print `X(<#double#>)` instead of an instantiated template spelling.

## `sources/llvm-project/clang/test/CodeCompletion/this-quals.cpp`
Purpose: verifies completion honors `this` cv-qualification inside lambdas. Important symbols are `foo::mut_func()` and `foo::const_func() const`; integration role is member visibility under implicit object qualifiers; risk is exposing mutable members in const contexts.

## `sources/llvm-project/clang/test/CodeCompletion/truncation.c`
Purpose: checks completion across included header/source boundaries and likely result truncation behavior. Dependencies are local header `truncation.c.h`, completion invoked once on the header path and twice on the source path, and expected suggestions `X`, `Xa`, `Y`; study note is this is a cross-file lookup fixture rather than semantic logic.

## `sources/llvm-project/clang/test/CodeCompletion/truncation.c.h`
Purpose: fixture header defining `struct X`, `struct Y`, and `struct Xa`. Integration role is providing multiple similarly named tags for completion ordering/truncation tests; risk is only test-corpus drift.

## `sources/llvm-project/clang/test/CodeCompletion/uninstantiated_params.cpp`
Purpose: ensures completion shows parameter types from uninstantiated template members correctly. Key symbols are `unique_ptr<T>::pointer` and `reset(pointer ptr = pointer())`; integration role is pretty-printing dependent typedefs in completion text; risk is losing default-argument or typedef spelling.

## `sources/llvm-project/clang/test/CodeCompletion/using-enum.cpp`
Purpose: checks code completion after `using enum` in C++20. Important config is `-std=c++20` and expected completion `AAA`; integration role is lookup at the enum-specifier site rather than importing enumerators; study note is it targets the grammar position immediately after `using enum`.

## `sources/llvm-project/clang/test/CodeCompletion/using-namespace.cpp`
Purpose: tests namespace completion after `using namespace`. Important symbols are nested/aliased namespaces `I1`, `I4`, `I5`, `N2`, `N4`; integration role is namespace-only candidate filtering; risk is ordinary-type leakage like `class N3`.

## `sources/llvm-project/clang/test/CodeCompletion/using.cpp`
Purpose: similar to the previous file but for plain `using` declarations, where ordinary names should appear too. Important symbols include namespace aliases plus shadowing local `int N3`; study note is this distinguishes `using` from `using namespace` candidate classes.

## `sources/llvm-project/clang/test/CodeCompletion/variadic-template.cpp`
Purpose: verifies overload-signature rendering for progressively expanded variadic arguments. Key symbol is `fun(T x, Args... args)` with completion checks at several comma positions; integration role is signature materialization from partial call context; risk is missing overload info or malformed repeated `args`.

## `sources/llvm-project/clang/test/CodeGen/2002-01-23-LoadQISIReloadFailure.c`
Purpose: very old codegen smoke regression for a reload failure. Key code is `w_cnt += *pp;` with uninitialized locals; integration is just `-emit-llvm` no-check compile success; risk is only backend/frontend crash reintroduction.

## `sources/llvm-project/clang/test/CodeGen/2002-01-24-ComplexSpaceInType.c`
Purpose: regression that type names with spaces not break emitted LLVM type names. Visible code uses an anonymous struct array `Array[10]`; integration is compile-only; study note is comment documents a historical `%complex int` naming bug.

## `sources/llvm-project/clang/test/CodeGen/2002-01-24-HandleCallInsnSEGV.c`
Purpose: regression for a crash around emitting a call followed by `return`. Important symbol is `ap_os_dso_unload` calling `dlclose(handle)`; integration is compile-only LLVM emission; risk is around call/terminator lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-ConditionalInCall.c`
Purpose: regression for ternary expressions inside call arguments. Key code is `foo(x, x ? 1.0 : 12.5, 1.0f);`; integration is compile-only; study note is this guards mixed-type conditional lowering in argument evaluation.

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-ReloadProblem.c`
Purpose: regression for avoiding old GCC reload/backend paths during LLVM emission. Key expression is a bitwise-or condition involving `tolower`; integration is compile-only; risk is mostly historical crash reintroduction.

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-TypeVarNameCollision.c`
Purpose: checks separate namespaces for typedef/type tags and variables in IR generation. Important symbols are `struct foo`, typedef `FOO`, static variable `foo[100]`; integration role is symbol-table handling during emission; risk is global/type naming collision.

## `sources/llvm-project/clang/test/CodeGen/2002-02-13-UnnamedLocal.c`
Purpose: regression for synthesizing stack slots for aggregates passed without clear source VAR_DECL metadata. Key symbols are `foostruct`, local `xqic`, and call `foo(xqic);`; study note is historical comment explains why generated allocas named `local` existed.

## `sources/llvm-project/clang/test/CodeGen/2002-02-14-EntryNodePreds.c`
Purpose: regression for illegal CFG edges to entry blocks. Important code is `do_merge` with infinite `while (1)` and early return through `basel->next`; integration is compile-only; risk is malformed LLVM predecessor structure.

## `sources/llvm-project/clang/test/CodeGen/2002-02-16-RenamingTest.c`
Purpose: verifies local variable shadowing is renamed cleanly in IR/debug names. Key pattern is nested blocks each redefining `X` with different types; integration is compile-only; study note is about SSA/local symbol naming hygiene.

## `sources/llvm-project/clang/test/CodeGen/2002-02-17-ArgumentAddress.c`
Purpose: broad ABI/codegen smoke for parameter passing, address-taking, arrays, and struct returns. Important symbols are `abc(&Z)`, `struct Test`, by-value struct args/returns, local array `B[200]`, and `struct STest2`; integration role is many small ABI cases in one file; risk is silent calling-convention or aggregate-lowering regressions.

## `sources/llvm-project/clang/test/CodeGen/2002-02-18-64bitConstant.c`
Purpose: regression for 64-bit integer literal handling. Key code is `long long Var = 123455678902ll; printf("%lld\n", Var);`; integration is compile-only; study note is literal parsing/storage width correctness.

## `sources/llvm-project/clang/test/CodeGen/2002-02-18-StaticData.c`
Purpose: smoke test for static/global data initializers including pointer arrays. Important symbols are globals `FOO`, `BAR`, `XX`, `procnames`, and `Data[] = { &FOO, &BAR, &XX };`; integration role is constant-data emission; risk is pointer initializer lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-03-11-LargeCharInString.c`
Purpose: regression for non-ASCII escape emission in string literals. Key code is `strcmp(X, "\037\213");`; integration is compile-only; risk is wrong IR byte encoding/sign-extension.

## `sources/llvm-project/clang/test/CodeGen/2002-03-12-ArrayInitialization.c`
Purpose: checks partial aggregate initialization across arrays, strings, nested arrays, floats, and structs. Important globals are `a`, `str`, `Arr`, `F`, `Array`, `B`; integration role is constant initializer completion/zero-fill; risk is omitted implicit zeros or malformed nested layouts.

## `sources/llvm-project/clang/test/CodeGen/2002-03-12-StructInitialize.c`
Purpose: smoke test for array-of-struct initialization with embedded char arrays. Key symbols are `Connection` and `link[3]`; integration is compile-only; risk is struct/string field padding or length mishandling.

## `sources/llvm-project/clang/test/CodeGen/2002-03-12-StructInitializer.c`
Purpose: same initializer shape as previous file but explicitly documents string-length bug in struct fields. Key symbols are identical `Connection` and `link[3]`; integration role is guarding constant string sizing inside aggregates.

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenPHINode.c`
Purpose: regression for PHI arity/predecessor consistency. Key code is partially initialized locals across `if/else` with return `asa+(int)Val`; integration is compile-only; risk is malformed SSA construction in unreachable/empty branches.

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-BrokenSSA.c`
Purpose: regression for uses not dominated by definitions in SSA building. Key code assigns `a = b + c` before initializing `b` and `c`; integration is compile-only; study note is intentionally undefined source used to stress internal SSA handling.

## `sources/llvm-project/clang/test/CodeGen/2002-03-14-QuotesInStrConst.c`
Purpose: checks quotes are escaped correctly in emitted string constants. Key return string is `"*** Word \"%s\" on line %d is not"`; integration is compile-only; risk is IR syntax breakage from unescaped quotes.

## `sources/llvm-project/clang/test/CodeGen/2002-04-07-SwitchStmt.c`
Purpose: smoke test for switch lowering with fallthrough and default in a loop. Key code is `switch (foo())` with grouped cases and intentional fallthrough to `printf`; integration is compile-only; risk is malformed CFG or case dispatch.

## `sources/llvm-project/clang/test/CodeGen/2002-04-08-LocalArray.c`
Purpose: regression for non-static local array initializer emission. Key code is a local `double student_t[30] = {...};`; integration is compile-only; risk is frontend failing to materialize stack constant data correctly.

## `sources/llvm-project/clang/test/CodeGen/2002-04-09-StructRetVal.c`
Purpose: checks ignoring a struct-returning call still lowers correctly. Key symbols are `struct S` and `func_returning_struct();` in `loop`; integration role is ABI handling of discarded aggregate return values.

## `sources/llvm-project/clang/test/CodeGen/2002-04-10-StructParameters.c`
Purpose: smoke for passing structs by value and address with mixed scalar extraction. Important symbols are packed-like `foo`, `testE`, recursive `test2`, and `test3(&Y)`; risk is field ordering/ABI mismatch.

## `sources/llvm-project/clang/test/CodeGen/2002-05-23-StaticValues.c`
Purpose: checks internal linkage marking for `static` globals/functions. Key symbols are global `X`, static `Y`, static `foo`, and returning `&Y`; integration is compile-only but tests visibility metadata indirectly.

## `sources/llvm-project/clang/test/CodeGen/2002-05-23-TypeNameCollision.c`
Purpose: regression for conflicts among struct tags, typedef names, enum tags, and typedefs. Important symbols are `struct foo` / typedef `foo`, `enum bar`, typedef `bar`; integration role is name resolution during IR emission; risk is namespace collision.

## `sources/llvm-project/clang/test/CodeGen/2002-06-25-FWriteInterfaceFailure.c`
Purpose: smoke test for stdio-like function declarations using opaque `FILE`. Important symbols are typedef `_IO_FILE FILE`, external `stderr`, and `fprintf(stderr, "testing\n");`; integration is compile-only call signature lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-07-14-MiscListTests.c`
Purpose: larger mixed regression covering opaque structs, recursive types, static locals, globals, recursion, and heap allocation. Important symbols are forward-declared `struct list`, typedef `list`, global list nodes, `InsertIntoListTail`, `FindData`, `DoListStuff`; integration role is broad frontend structural coverage; risk is many ABI/data-layout corners in one file.

## `sources/llvm-project/clang/test/CodeGen/2002-07-14-MiscTests.c`
Purpose: assorted frontend/codegen stress cases: FP compares, pointer/integer casts, static locals, struct returns. Important symbols include `memset_impl`, `localmalloc`, `PBVTest`, `testRetStruct`, and `CallRetStruct`; study note is this is a catch-all historical corpus with few explicit output checks.

## `sources/llvm-project/clang/test/CodeGen/2002-07-14-MiscTests2.c`
Purpose: minimal regression for `?:` inside a call argument. Key code is `fp (12, Ext ? Ext : "<none>");`; integration is compile-only; risk is incorrect conditional-expression type/codegen.

## `sources/llvm-project/clang/test/CodeGen/2002-07-14-MiscTests3.c`
Purpose: very broad stress file spanning structs/unions, function pointers, inline undefined behavior, array decay, recursion, casts, loops, string routines, and many ABI edges. Important symbols are `struct Quad`, `PtrFunc`, `SmallArgs`, `F0/F1`, `BadFunc`, `Func`, `ArrayParam`, `MathFunc`, plus custom `strcpy/strcat/strcmp`; integration role is “kitchen sink” legacy regression coverage; risk is low signal per case but wide surface area.

## `sources/llvm-project/clang/test/CodeGen/2002-07-16-HardStringInit.c`
Purpose: checks multi-dimensional char-array initialization from multiple string literals. Key symbol is `auto_kibitz_list[100][20]`; integration is compile-only constant aggregate lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-07-17-StringConstant.c`
Purpose: smoke test for backslash-heavy string literal emission. Key return is `"\\begin{"`; risk is escape handling in IR strings.

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-SubregSetAssertion.c`
Purpose: regression for returning a union containing a pointer field. Key symbols are `union X { void *B; }`, local `A.B = (void*)123`, and returning `A`; integration role is aggregate return lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-UnionTest.c`
Purpose: exercises union layout/access with multiple scalar and aggregate members. Important symbols are recursive `union Q`, `union X`, and assignments to `C`, `A`, `B`, `Z`; risk is type punning storage/layout correctness in emitted IR.

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-VarArgsCallFailure.c`
Purpose: smoke test for varargs call emission with post-increment side effect. Key code is `test(Buf, "n%%%d", tcount++);`; integration is compile-only; risk is argument order/format-string constant lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-07-31-BadAssert.c`
Purpose: regression for simple struct-pointer store through helper call. Key symbols are `InternalFPF`, `SetInternalFPFZero`, `denormalize`; integration is compile-only and guards against internal assertions.

## `sources/llvm-project/clang/test/CodeGen/2002-07-31-SubregFailure.c`
Purpose: regression around union containing pointer-to-array and arithmetic on it. Key symbols are `ptrs abase; abase.ap+=27; Assignment(*abase.ap);`; risk is pointer-to-array scaling and union access lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-08-02-UnionTest.c`
Purpose: regression for union return values being wrongly promoted to registers. Important symbols are `union X`, `foo()` returning pointer-filled union, and `printf("0x%p", test.B);`; integration role is ABI correctness for small unions.

## `sources/llvm-project/clang/test/CodeGen/2002-08-19-RecursiveLocals.c`
Purpose: smoke test for mutually referential static and external globals. Important symbols are `struct list A/B/C/D` with forward declarations; integration is global initializer/reference emission; risk is self-referential constant resolution.

## `sources/llvm-project/clang/test/CodeGen/2002-09-08-PointerShifts.c`
Purpose: minimal pointer-indexing regression. Key code is `return A[X];`; integration is compile-only and effectively checks GEP scaling.

## `sources/llvm-project/clang/test/CodeGen/2002-09-18-UnionProblem.c`
Purpose: checks union of struct and scalar used to synthesize a `short`. Key symbols are `DWunion rr`, writes to `rr.s.high`, returns `rr.ll`; risk is union field aliasing/layout.

## `sources/llvm-project/clang/test/CodeGen/2002-09-19-StarInLabel.c`
Purpose: regression for asm-renamed entry-point-like function names. Important symbols are `start`, `_start`, `__start` with `__asm__` labels; integration role is symbol naming, not control flow.

## `sources/llvm-project/clang/test/CodeGen/2002-10-12-TooManyArguments.c`
Purpose: erroneous-source regression that should still compile to LLVM without crashing. Key code is calling `foo(1, 2, 3);` though `foo()` is declared without params; study note is old C permissiveness edge.

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-GlobalBoolTest.c`
Purpose: smoke test for global `_Bool` emission. Only symbol is `_Bool X = 0;`; integration is compile-only global type lowering.

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-GlobalConstantTest.c`
Purpose: checks constant vs mutable global emission. Important symbols are `const char *W`, `const int X`, `int Y`, `const char * const Z`; study note is linkage/constness mapping to LLVM globals.

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-GlobalRedefinition.c`
Purpose: regression for extern declaration followed by definition of same global array. Key symbol is `algbrfile[9]`; integration role is global merging without duplicate-emission issues.

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-StructParameters.c`
Purpose: ABI smoke for passing a small struct by value after taking its address locally. Important symbols are `compile_stack_type`, `foo(&CST)`, and `bar(CST, 12);`; risk is by-value struct lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-01-30-UnionInit.c`
Purpose: checks nested-aggregate initialization of a union’s struct member. Key symbol is `union foo V = { {1, 2} };`; integration role is constant initializer selection for first union arm.

## `sources/llvm-project/clang/test/CodeGen/2003-03-03-DeferredType.c`
Purpose: regression for forward declaration of a struct before completing its definition after an instance declaration. Key symbols are `struct foo A;` then completed `struct foo`; risk is deferred type completion in IR.

## `sources/llvm-project/clang/test/CodeGen/2003-06-22-UnionCrash.c`
Purpose: smoke test for a struct containing an anonymous union of arrays. Important symbol is `struct Blend_Map_Entry` with `float[5]` / `double[2]` union; compile-only guard against crash on layout.

## `sources/llvm-project/clang/test/CodeGen/2003-06-23-GCC-fold-infinite-recursion.c`
Purpose: regression for expression folding on chained negations/subtractions. Key code is `return -(A-B) - (C-D);`; integration is compile-only arithmetic lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-06-26-CFECrash.c`
Purpose: regression for assignment from an inline array member to a pointer field. Key symbols are `Uz_Globs G; G.pInfo = G.info;`; integration role is array-to-pointer decay in global struct access.

## `sources/llvm-project/clang/test/CodeGen/2003-06-29-MultipleFunctionDefinition.c`
Purpose: checks gnu89 handling of `extern inline` plus out-of-line definition. Key symbol is `test`; integration is linkage/inline semantics rather than IR content.

## `sources/llvm-project/clang/test/CodeGen/2003-07-22-ArrayAccessTypeSafety.c`
Purpose: verifies array indexing and commuted indexing avoid unsafe bitcasts. Important config is grep-based `not grep bitcast`; key code is `array[N] = N[array] = 33;`; study note is pointer arithmetic should remain typed.

## `sources/llvm-project/clang/test/CodeGen/2003-08-17-DeadCodeShortCircuit.c`
Purpose: regression ensuring dead code after `return 0;` does not miscompile/emit problematic short-circuit logic. Key code is unreachable `return (pos && color);`; integration is compile-only optimization-safety smoke.

## `sources/llvm-project/clang/test/CodeGen/2003-08-18-SigSetJmp.c`
Purpose: checks lowering of `sigsetjmp` buffer usage on Darwin x86_64. Important symbols are `_JBLEN`, `sigjmp_buf`, `sigsetjmp(B, 1);`; integration role is ABI/builtin library call handling.

## `sources/llvm-project/clang/test/CodeGen/2003-08-18-StructAsValue.c`
Purpose: regression for conditional operator returning structs by value. Key symbols are `event_t foo = {1}, bar = {2}; return X ? foo : bar;`; risk is aggregate select lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-08-20-BadBitfieldRef.c`
Purpose: compile-only regression for short-circuit comparison on pointer-indexed chars. Key code is `ap[1] == '-' && ap[2] == 0;`; comments imply prior codegen issue despite no bitfield in visible source.

## `sources/llvm-project/clang/test/CodeGen/2003-08-20-PrototypeMismatch.c`
Purpose: old-style definition/prototype mismatch regression. Important symbols are `static int foo(int);` defined as K&R `foo(C) char C;`; integration role is prototype reconciliation during emission.

## `sources/llvm-project/clang/test/CodeGen/2003-08-20-vfork-bug.c`
Purpose: checks `vfork` declaration gets `returns_twice` even with and without builtin knowledge. Key check is on emitted declaration attributes; integration is builtin/libcall modeling.

## `sources/llvm-project/clang/test/CodeGen/2003-08-21-BinOp-Type-Mismatch.c`
Purpose: regression for pointer/integer conditional comparison typing. Key code compares `(struct bar *) focus` against ternary choosing cast `frame` or `0`; risk is illegal mixed-type IR.

## `sources/llvm-project/clang/test/CodeGen/2003-08-21-StmtExpr.c`
Purpose: smoke test for GNU statement expression yielding a struct temporary. Key code is `bar(({ structty mask; mask; }));`; integration is statement-expression lowering with aggregate result.

## `sources/llvm-project/clang/test/CodeGen/2003-08-21-WideString.c`
Purpose: checks wide-string global initialization without `<wchar.h>`. Important config is portable `wchar_t` typedef logic and global `syms = { L"NUL" };`; integration role is target-dependent wide-char element sizing.

## `sources/llvm-project/clang/test/CodeGen/2003-08-23-LocalUnionTest.c`
Purpose: regression for local type shadowing with unions. Key code declares parameter `union foo* F` then inner-scope `union foo { float X; } A;`; risk is local type identity confusion.

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-BitFieldStruct.c`
Purpose: checks bitfield access in a struct with surrounding scalars. Key symbol is `word_limit->final = (word_limit->final && word_limit->final);`; integration is load-mask-store generation.

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-HugeCharConst.c`
Purpose: smoke test for string literal containing high-bit bytes. Key code initializes `unsigned char int_latin1[] = "f\200\372b\200\343\200\340";`; risk is correct byte emission.

## `sources/llvm-project/clang/test/CodeGen/2003-08-29-StructLayoutBug.c`
Purpose: layout regression for bitfield/array/bitfield ordering in a struct. Key symbol is `struct foo { unsigned int I:1; unsigned char J[1]; unsigned int K:1; };`; integration is type layout only.

## `sources/llvm-project/clang/test/CodeGen/2003-08-30-AggregateInitializer.c`
Purpose: checks initialization of a struct containing bitfields, nested struct, array, and trailing bitfield. Important symbol is global `struct foo F = { 1, { 7 }, { 123 } , 1 };`; risk is constant layout packing.

## `sources/llvm-project/clang/test/CodeGen/2003-08-30-LargeIntegerBitfieldMember.c`
Purpose: layout smoke for bitfields around a large 2D byte array member. Key symbol is global `struct foo F;`; integration role is type lowering only.

## `sources/llvm-project/clang/test/CodeGen/2003-09-18-BitfieldTests.c`
Purpose: targeted bitfield operation coverage: addressability of non-bitfields, inc/dec, store, load, and array indexing. Important symbols are `BF::A`, `BF::B`, `BF::C` and functions `test1`-`test5`; integration role is complete bitfield access lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-09-30-StructLayout.c`
Purpose: simple enum-containing struct layout regression. Key symbol is `struct St` with `unsigned char`, enums, and `float`; integration role is correct field offsets used by `A->D = ENUM_VAL;`.

## `sources/llvm-project/clang/test/CodeGen/2003-10-02-UnionLValueError.c`
Purpose: regression for passing a union member array as `char*` format string. Key code is `sprintf(buffer, u->s);`; integration is union-member lvalue decay.

## `sources/llvm-project/clang/test/CodeGen/2003-10-06-NegateExprType.c`
Purpose: compile-only regression for pointer subtraction expression used as a discarded value. Key code is `B - &A[5];`; study note is about expression typing and IR emission for unused pointer diffs.

## `sources/llvm-project/clang/test/CodeGen/2003-10-09-UnionInitializerBug.c`
Purpose: checks zero-initialization of nested union inside a struct. Important symbol is global `struct Bar test = {0};`; risk is proper first-member/aggregate zero fill.

## `sources/llvm-project/clang/test/CodeGen/2003-10-28-ident.c`
Purpose: smoke test for file-scope `#ident`. Important config is compile-only; integration role is accepting directive without breaking IR emission.

## `sources/llvm-project/clang/test/CodeGen/2003-10-29-AsmRename.c`
Purpose: verifies `__asm__` renaming redirects references correctly even when another C symbol shares the target asm name. Important symbols are `Func` asm-renamed to `Func64`, real `Func64`, and `test()` calls; risk is wrong call target or duplicate symbol generation.

## `sources/llvm-project/clang/test/CodeGen/2003-11-01-C99-CompoundLiteral.c`
Purpose: regression for designated initialization with compound literals in C99. Key code is `work = { lock: (spinlock_t) { 0 }, };`; integration is initializer lowering for named fields.

## `sources/llvm-project/clang/test/CodeGen/2003-11-01-EmptyStructCrash.c`
Purpose: checks empty-struct globals can have their address taken. Important symbols are typedef `the_coolest_struct_in_the_world`, extern `xyzzy`, and `return &xyzzy;`; risk is zero-sized object address semantics.

## `sources/llvm-project/clang/test/CodeGen/2003-11-01-GlobalUnionInit.c`
Purpose: smoke test for union global initialized via inner struct. Key symbol is `bdf_prm = {{30}};`; integration is nested-brace union initializer handling.

## `sources/llvm-project/clang/test/CodeGen/2003-11-03-AddrArrayElement.c`
Purpose: checks address-of-array-element lowers to GEP rather than casts/arithmetic. Important symbol is global `char Global[100];` and `return &Global[i];`; integration is typed pointer arithmetic emission.

## `sources/llvm-project/clang/test/CodeGen/2003-11-04-EmptyStruct.c`
Purpose: regression for assigning an empty struct compound literal to a field. Key symbols are `rwlock_t` and `fs->lock = (rwlock_t) { };`; risk is zero-sized aggregate copy handling.

## `sources/llvm-project/clang/test/CodeGen/2003-11-04-OutOfMemory.c`
Purpose: compile-only regression for large constant expression in `switch` case. Key code is `case ((long)(~0UL>>1))`; integration role is folding/constant typing.

## `sources/llvm-project/clang/test/CodeGen/2003-11-08-PointerSubNotGetelementptr.c`
Purpose: checks pointer subtraction by constant is emitted as GEP. Key functions are `test(char* C) { return C-1; }` and `test2(int* I)`; integration is pointer arithmetic canonicalization.

## `sources/llvm-project/clang/test/CodeGen/2003-11-12-VoidString.c`
Purpose: smoke test for casting string literal to `void` as an expression statement. Key code is `((void)"query_newnamebuf");`; integration is side-effect-free constant handling.

## `sources/llvm-project/clang/test/CodeGen/2003-11-13-TypeSafety.c`
Purpose: checks pointer addition uses GEP. Key function is `return X + Y;` with grep for `getelementptr`; integration is typed IR rather than byte-address arithmetic.

## `sources/llvm-project/clang/test/CodeGen/2003-11-16-StaticArrayInit.c`
Purpose: regression for static local pointer initialized from another static local array symbol. Key symbols are `static char x[10]; static char *xend = x + 10;`; risk is local static initializer address arithmetic.

## `sources/llvm-project/clang/test/CodeGen/2003-11-18-CondExprLValue.c`
Purpose: smoke test for field access off a conditional expression returning structs. Key code is `(addr ? prot : ((pgprot_t) { 0x001 } )).pgprot;`; integration is conditional lvalue/rvalue handling.

## `sources/llvm-project/clang/test/CodeGen/2003-11-19-AddressOfRegister.c`
Purpose: regression for array/member access off a `register` pointer variable. Key symbol is `register struct item *aa; aa[nt].delta;`; risk is front-end restrictions on register-address-like uses.

## `sources/llvm-project/clang/test/CodeGen/2003-11-19-BitFieldArray.c`
Purpose: layout/access regression where a normal array member precedes a bitfield. Key access is `channel->partial_write_buf[0];`; integration is struct indexing across bitfields.

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-Bitfields.c`
Purpose: similar layout/access regression with array after bitfield-containing prefix. Key code writes `cachel->font_specified[0] = 0;`; risk is offset computation around bitfields.

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-ComplexDivision.c`
Purpose: smoke test for complex/scalar division. Key code is `C / D;` with `__complex__ double C`; integration is libcall or IR complex arithmetic lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-11-20-UnionBitfield.c`
Purpose: compile-only regression for stack-allocated struct with bitfield assignment. Key symbol is `struct printf_spec spec; spec.minus_flag = 1;`; risk is local bitfield lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-11-26-PointerShift.c`
Purpose: regression for integer tests on cast pointer values. Key code is `if (2 & (unsigned long) buff) result += 1;`; integration is ptr-to-int conversion correctness.

## `sources/llvm-project/clang/test/CodeGen/2003-11-27-ConstructorCast.c`
Purpose: smoke test for nested aggregate cast initialization of a struct containing a union. Key code is `(struct thread_struct) { {{0}} };`; risk is brace depth and union-member selection.

## `sources/llvm-project/clang/test/CodeGen/2003-11-27-UnionCtorInitialization.c`
Purpose: same family as previous file but with larger inner struct. Important symbol is `thread` initialized from `{{{0}}}`; integration is nested union ctor lowering.

## `sources/llvm-project/clang/test/CodeGen/2003-12-14-ExternInlineSupport.c`
Purpose: checks `extern __inline__` in gnu89 does not emit an unused out-of-line definition. Key check is `CHECK-NOT: dead_function`; integration role is inline/linkage semantics.

## `sources/llvm-project/clang/test/CodeGen/2004-01-01-UnknownInitSize.c`
Purpose: regression for flexible-array-member initializer where total size is source-level unusual. Important symbols are `struct one { int a; int values[]; }; struct one hobbit = {5, {1, 2, 3}};`; risk is sizing during constant emission.

## `sources/llvm-project/clang/test/CodeGen/2004-01-08-ExternInlineRedefine.c`
Purpose: checks gnu89 permits `extern __inline` plus regular definition without IR issues. Key symbol is `__strtol_l`; integration is linkage merging.

## `sources/llvm-project/clang/test/CodeGen/2004-02-12-LargeAggregateCopy.c`
Purpose: verifies large aggregate assignment becomes `llvm.memcpy`. Important symbols are `struct X { int V[10000]; }; Global1, Global2;`; integration is optimizer-friendly aggregate copy lowering.

## `sources/llvm-project/clang/test/CodeGen/2004-02-13-BuiltinFrameReturnAddress.c`
Purpose: checks builtins lower to LLVM intrinsics. Key functions are `__builtin_return_address(1)` and `__builtin_frame_address(0)` with checks for `llvm.returnaddress`/`llvm.frameaddress`.

## `sources/llvm-project/clang/test/CodeGen/2004-02-13-IllegalVararg.c`
Purpose: erroneous/target-sensitive regression ensuring illegal float vararg extraction does not break codegen. Important config is `XFAIL` for arm64-apple; key code uses `__builtin_va_arg(ap, float)`.

## `sources/llvm-project/clang/test/CodeGen/2004-02-13-Memset.c`
Purpose: checks known library calls become `llvm.memset`. Important symbols are `memset(X, 4, 1000);` and `bzero(Y, 100);`; integration is builtin/libcall folding.

## `sources/llvm-project/clang/test/CodeGen/2004-02-14-ZeroInitializer.c`
Purpose: verifies zero-initialized global arrays use `zeroinitializer`. Only symbol is `int X[1000];`; integration is constant emission.

## `sources/llvm-project/clang/test/CodeGen/2004-02-20-Builtins.c`
Purpose: ensures user-declared `sqrt` is not treated as a builtin in emitted IR text. Important symbols are `double sqrt(double x);` and `zsqrtxxx(float num)`; study note is the `CHECK-LABEL: !llvm.ident` avoids false positives in metadata.

## `sources/llvm-project/clang/test/CodeGen/2004-03-07-ComplexDivEquals.c`
Purpose: smoke test for `/=` on complex values. Key code is `D /= X;`; integration is complex compound-assignment lowering.

## `sources/llvm-project/clang/test/CodeGen/2004-03-07-ExternalConstant.c`
Purpose: checks external `const` arrays are still marked constant in LLVM. Key symbols are `extern const int a[];` and `return a[0];`; integration is global attribute emission.

## `sources/llvm-project/clang/test/CodeGen/2004-03-09-LargeArrayInitializers.c`
Purpose: stress test for efficient lowering of large local constant initializers. Important locals are `XX[1000]`, `S[1000]`, and a very large `array[]`; risk is excessive IR bloat or slow constant materialization.

## `sources/llvm-project/clang/test/CodeGen/2004-03-15-SimpleIndirectGoto.c`
Purpose: regression for GNU labels-as-values and indirect goto lowering. Important symbols are `static const void *l[] = {&&lab0, &&end};` and `goto *l[*pc];`; integration role is non-standard control flow emission.

## `sources/llvm-project/clang/test/CodeGen/2004-03-16-AsmRegisterCrash.c`
Purpose: checks explicit asm register variables compile on ARM and x86_64. Key symbol is `register int X __asm__("r1"/"ebx");`; integration is target-specific register variable handling.

## `sources/llvm-project/clang/test/CodeGen/2004-05-07-VarArrays.c`
Purpose: smoke test for VLA parameter types. Key function is `foo(int len, char arr[][len], int X)` returning `arr[X][0]`; integration is VLA type lowering in function signatures.

## `sources/llvm-project/clang/test/CodeGen/2004-05-21-IncompleteEnum.c`
Purpose: compile-only check for pointer to incomplete enum type. Key function is `void test(enum foo *X)`; integration is type completeness rules in IR lowering.

## `sources/llvm-project/clang/test/CodeGen/2004-06-08-OpaqueStructArg.c`
Purpose: regression for opaque struct mentioned in parameter type but not completed. Important symbols are `struct fu; void foo(struct fu);` and `foo;` expression in `bar`; risk is opaque-value type handling.

## `sources/llvm-project/clang/test/CodeGen/2004-06-17-UnorderedBuiltins.c`
Purpose: checks floating-point comparison builtins compile for float and double. Important symbols are globals `A`-`H` assigned from `__builtin_isgreater` family; integration is builtin expansion coverage.

## `sources/llvm-project/clang/test/CodeGen/2004-06-17-UnorderedCompares.c`
Purpose: stronger version of previous test asserting those builtins lower without function calls. Important config is `CHECK-NOT: call`; integration is direct IR compare generation.

## `sources/llvm-project/clang/test/CodeGen/2004-06-18-VariableLengthArrayOfStructures.c`
Purpose: smoke test for VLA of empty structs. Key code is `struct S comps[a]; comps[0];`; risk is zero-sized element/VLA handling.

## `sources/llvm-project/clang/test/CodeGen/2004-07-06-FunctionCast.c`
Purpose: checks a function can be referenced and cast to `void` without use-site codegen issues. Key code is `(void)unused_func;`; integration is symbol reference only.

## `sources/llvm-project/clang/test/CodeGen/2004-08-06-LargeStructTest.c`
Purpose: stress test for large generated struct layouts from macros. Important symbols are macros `A/B/C`, `struct foo` with hundreds of fields, and field access `xA1 + yFF + zC4`; risk is indexing/layout correctness at scale.

## `sources/llvm-project/clang/test/CodeGen/2004-11-25-UnnamedBitfieldPadding.c`
Purpose: regression for unnamed bitfield padding in struct layout. Important symbol is `addr_diff_vec_flags` with `unsigned : 1;`; integration is type size/alignment.

## `sources/llvm-project/clang/test/CodeGen/2004-11-27-StaticFunctionRedeclare.c`
Purpose: checks local redeclaration of a static function name does not create unresolved external references. Important symbols are `static int func();`, inner `int func(void);`, `foo(func);`, and `CHECK` for internal `@func`; integration is scope/linkage merging.

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-ConstantInits.c`
Purpose: detailed test for constant initializer folding involving offsets, pointer arithmetic, static locals, and array subscripts. Important symbols are `struct X`, globals `i`, `Arr`, static locals `i23`/`X`, functions `test`, `foo`, `foo2`, and extensive IR checks; integration role is frontend constant evaluator plus GEP emission; study note is this is higher-value than many compile-only regressions because it asserts exact IR.

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-PointerDifference.c`
Purpose: checks pointer difference lowers to exact signed division by element size. Key check is `sdiv exact`; function is `Diff(int *P, int *Q)`.

## `sources/llvm-project/clang/test/CodeGen/2005-01-02-VAArgError-ICE.c`
Purpose: erroneous-source regression ensuring bad `va_start` usage does not ICE. Key code is `__builtin_va_start(args,a);` when `a` is not the last named arg; integration is error-path robustness.

## `sources/llvm-project/clang/test/CodeGen/2005-02-20-AggregateSAVEEXPR.c`
Purpose: compile-only regression for converting `__complex float` to `creal(_Complex double)`. Key function is `foo(__complex float c) { return creal(c); }`; risk is save-expression/type conversion handling.

## `sources/llvm-project/clang/test/CodeGen/2005-02-27-MarkGlobalConstant.c`
Purpose: ensures synthetic globals for large string initializers are marked constant. Key local `char Blah[] = "...";` and `bar(Blah);`; integration is literal hoisting attributes.

## `sources/llvm-project/clang/test/CodeGen/2005-03-05-OffsetOfHack.c`
Purpose: checks offset-of style pointer arithmetic in array bounds compiles. Important symbols are zero-length array field `field[0]`, macro `OFFS`, and `int foo[OFFS];`; study note is this is pre-`offsetof` hack coverage.

## `sources/llvm-project/clang/test/CodeGen/2005-03-06-OffsetOfStructCrash.c`
Purpose: regression for taking the address and integer cast of a field from a null-based pointer expression. Key functions `test1` and `test2`; risk is null-based constant GEP emission.

## `sources/llvm-project/clang/test/CodeGen/2005-03-11-Prefetch.c`
Purpose: verifies `__builtin_prefetch` lowers to `llvm.prefetch`. Key code calls builtin with default and write-prefetch modes.

## `sources/llvm-project/clang/test/CodeGen/2005-04-09-ComplexOps.c`
Purpose: smoke test for complex multiply, unary ops, equality, and inequality. Important symbols are macro `I 1.0iF`, function `test`, and comparisons `EQ`/`NE`; integration is complex arithmetic lowering.

## `sources/llvm-project/clang/test/CodeGen/2005-05-10-GlobalUnionInit.c`
Purpose: regression for nested union global initialized with a pointer literal. Key symbol is `union A E = { { (double*)12312 } };`; risk is nested-union constant emission.

## `sources/llvm-project/clang/test/CodeGen/2005-06-15-ExpandGotoInternalProblem.c`
Purpose: regression for control-flow simplification on a loop with unreachable assignment after `break`. Key code is the `for` loop inside `foo`; integration includes running `opt -O3` after emission, so this guards optimizer-valid IR too.

## `sources/llvm-project/clang/test/CodeGen/2005-07-26-UnionInitCrash.c`
Purpose: crash regression for brace-list initialization of an anonymous union with array and double members. Key symbol is `EQ1 = {0,0,0,0,0,0,0,0};`.

## `sources/llvm-project/clang/test/CodeGen/2005-07-28-IncorrectWeakGlobal.c`
Purpose: checks a defined global previously declared `extern` is not emitted `weak`. Important symbol is `TheGlobal`; integration is linkage correctness.

## `sources/llvm-project/clang/test/CodeGen/2005-09-20-ComplexConstants.c`
Purpose: smoke test for array of `_Complex double` constants. Key symbol is `const double _Complex x[] = {0,1,...,9};`; integration is complex constant layout.

## `sources/llvm-project/clang/test/CodeGen/2005-09-24-AsmUserPrefix.c`
Purpose: checks asm labels/user prefixes survive optimization/codegen without extra underscore form. Key symbol is `foo(void) __asm__("foo2");`; integration spans IR, `opt`, and `llc`.

## `sources/llvm-project/clang/test/CodeGen/2005-09-24-BitFieldCrash.c`
Purpose: regression for reading a bitfield nested inside a union alternative. Important symbols are `union tree_node`, `function_decl.built_in_class : 2`, and comparison `!= 0`; risk is deep aggregate path bitfield extraction.

## `sources/llvm-project/clang/test/CodeGen/2005-12-04-AttributeUsed.c`
Purpose: verifies `__attribute__((used))` populates `@llvm.used`. Key symbols are global `X`, unused `Y`, and function `foo`; integration role is metadata/global retention.

## `sources/llvm-project/clang/test/CodeGen/2006-01-13-Includes.c`
Purpose: debug-info regression ensuring source paths appear correctly. Key check looks for `test...CodeGen` in debug output; functional code is just `printf("Hello World\n");`.

## `sources/llvm-project/clang/test/CodeGen/2006-01-13-StackSave.c`
Purpose: checks loops with per-iteration VLAs emit `llvm.stacksave`. Important symbols are `int VLA[i]; external(VLA);`; integration is dynamic stack restoration semantics.

## `sources/llvm-project/clang/test/CodeGen/2006-01-16-BitCountIntrinsicsUnsigned.c`
Purpose: ensures `__builtin_clz` lowers to `llvm.ctlz.i32` for both signed and unsigned argument types. Key functions are `t2` and `t1`.

## `sources/llvm-project/clang/test/CodeGen/2006-01-23-FileScopeAsm.c`
Purpose: checks multiple file-scope `__asm__` strings become module asm blocks. Important config is `UNSUPPORTED` on z/OS; integration is module-level assembly emission.

## `sources/llvm-project/clang/test/CodeGen/2006-03-03-MissingInitializer.c`
Purpose: regression for local aggregate init referencing a static local. Key symbols are `static int nate = 0; struct X bob = { &nate, 14 };`; integration is local constant initialization plus global emission of the static.

## `sources/llvm-project/clang/test/CodeGen/2006-03-16-VectorCtor.c`
Purpose: checks generic vector literal construction and multiplication. Important symbols are typedef `v4si`, vector compound literal `(v4si){ X, X, X, X }`, and global `G`; risk is scalar-to-vector conversions.

## `sources/llvm-project/clang/test/CodeGen/2006-03-17-KnRMismatch.c`
Purpose: compile-only regression for K&R-style function definition with narrower declared parameter type. Key symbol is `regnode(op) char op;`; integration is prototype synthesis.

## `sources/llvm-project/clang/test/CodeGen/2006-05-19-SingleEltReturn.c`
Purpose: ABI test for returning and passing aggregates that contain a single double nested inside another struct. Important symbols are `struct X`, `struct Y`, `bar`, `foo`, and x86_32 `sret` checks; integration is concrete calling convention lowering.

## `sources/llvm-project/clang/test/CodeGen/2006-07-31-PR854.c`
Purpose: regression for sectioned kernel-style symbol-export globals. Important symbols are `loops_per_jiffy`, `__kstrtab_loops_per_jiffy`, `__ksymtab_loops_per_jiffy` with `section` and `__used__` attributes; risk is constant pointer-to-global initializers in custom sections.

## `sources/llvm-project/clang/test/CodeGen/2006-09-11-BitfieldRefCrash.c`
Purpose: regression for accessing a small bitfield following a wide bitfield. Key symbol is `state_struct.valid : 2`; integration is load-mask extraction.

## `sources/llvm-project/clang/test/CodeGen/2006-09-18-fwrite-cast-crash.c`
Purpose: compile-only regression for casting `fwrite` to an incompatible function-pointer type. Key code performs a casted tail call expression; risk is function pointer cast handling.

## `sources/llvm-project/clang/test/CodeGen/2006-09-21-IncompleteElementType.c`
Purpose: negative test that arrays of incomplete element type are rejected without crashing. Key code is `struct A X[(927 - 37) / sizeof(struct A)];`; integration is failure-path robustness.

## `sources/llvm-project/clang/test/CodeGen/2006-09-25-DebugFilename.c`
Purpose: negative debug-info regression involving included header and undeclared identifier error. Important dependency is local header `2006-09-25-DebugFilename.h`; integration ensures diagnostics/debug filename plumbing stays stable.

## `sources/llvm-project/clang/test/CodeGen/2006-09-25-DebugFilename.h`
Purpose: header fixture defining `exfunc` and inline `hfunc1`. Integration role is included source for debug filename/error attribution tests.

## `sources/llvm-project/clang/test/CodeGen/2006-09-28-SimpleAsm.c`
Purpose: checks extended and non-extended inline asm string escaping in emitted IR. Important symbols are two `asm volatile` blocks with `%`, `%%`, and `%=` usage; integration is asm string canonicalization.

## `sources/llvm-project/clang/test/CodeGen/2006-10-30-ArrayCrash.c`
Purpose: crash regression for accessing a bitfield in a struct with preceding array member under `-O3`. Key symbols are `struct S { short f1[3]; unsigned int f2 : 1; }; if (A->f2) foo();`.

## `sources/llvm-project/clang/test/CodeGen/2006-12-14-ordered_expr.c`
Purpose: checks `!__builtin_isunordered(X, Y)` lowers to ordered FP compare. Key check is `fcmp ord float %X, %Y`.

## `sources/llvm-project/clang/test/CodeGen/2007-01-06-KNR-Proto.c`
Purpose: regression for K&R definition corresponding to a prototype with function-pointer parameter. Key symbol is `svc_register`; integration is old-style prototype reconciliation.

## `sources/llvm-project/clang/test/CodeGen/2007-01-20-VectorICE.c`
Purpose: compile-only regression for conditional expression between vector casts under strict vector conversions. Important symbols are `__v2di`, `__v4si`, and ternary `(__v4si)bar() : (__v4si)bar()`; risk is vector cast ICE.

## `sources/llvm-project/clang/test/CodeGen/2007-01-24-InlineAsmCModifier.c`
Purpose: verifies inline-asm `%c` immediate modifier strips prefixes while `%0` retains normal form. Key checks are integer literals `789514` and `123`.

## `sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue-2.c`
Purpose: regression for constant pointer-to-subobject formed from integer literal base. Key symbol is `struct S *const p = &((struct T * const) (0x4000))->t;`; integration is constant address calculation.

## `sources/llvm-project/clang/test/CodeGen/2007-02-04-AddrLValue.c`
Purpose: similar address-lvalue regression using compound literal and cast to `char*`. Key initializer is `((char *)&((T3) {1, (char *) 1}))`; risk is temporary-address constant formation.

## `sources/llvm-project/clang/test/CodeGen/2007-02-04-EmptyStruct.c`
Purpose: smoke test for pointer arithmetic on pointers to empty structs. Key code is `p++;`; integration is zero-sized type semantics.

## `sources/llvm-project/clang/test/CodeGen/2007-02-07-AddrLabel.c`
Purpose: regression for address-of-label and indirect goto. Important code is `ptr = &&label; goto *ptr;`; integration is GNU computed-goto lowering.

## `sources/llvm-project/clang/test/CodeGen/2007-02-16-VoidPtrDiff.c`
Purpose: compile-only regression for pointer arithmetic/difference on `void*`. Key code is `(ptr - ((void *) test + 0x2000));`; risk is GNU extension typing.

## `sources/llvm-project/clang/test/CodeGen/2007-02-25-C-DotDotDot.c`
Purpose: checks a zero-parameter static function is called with its true prototype, not varargs. Key symbols are `static float foo()` and `bar() { return foo()*10.0; }`; integration is call signature correctness.

## `sources/llvm-project/clang/test/CodeGen/2007-03-01-VarSizeArrayIdx.c`
Purpose: verifies VLA indexing emits multiplication for row strides. Key function is `foo(int w, float A[][w], int g, int h)` with grep for `mul`.

## `sources/llvm-project/clang/test/CodeGen/2007-03-26-BitfieldAfterZeroWidth.c`
Purpose: layout regression combining empty struct member, packed struct, and trailing bitfield after zero-sized effect. Key symbol is packed global `y`; integration is layout only.

## `sources/llvm-project/clang/test/CodeGen/2007-03-26-ZeroWidthBitfield.c`
Purpose: compile-only test for a struct containing only a zero-width bitfield. Key symbol is `struct Z { int :0; } z;`; risk is zero-sized/align-only layout.

## `sources/llvm-project/clang/test/CodeGen/2007-03-27-VarLengthArray.c`
Purpose: checks VLA element access lowers with typed GEP. Key symbols are local `int x[n]; f(x); return x[m];`; integration is VLA stack layout.

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PackedBitFields-2.c`
Purpose: smoke test for packed struct with several large bitfields and trailing scalar. Key symbol is `struct F f1; f1.l = 5;`; integration is packed layout correctness.

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PackedBitFields.c`
Purpose: similar packed-bitfield layout regression with scalar first and bitfields after. Key code writes `e1.k = 5;`; risk is packed storage unit math.

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PackedStruct.c`
Purpose: checks `#pragma pack(push, 2)` affects struct initialization/layout. Important symbols are `struct MyStruct` and local `MS = { tB, 0 };`; integration is pragma-pack handling.

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PadBeforeZeroLengthField.c`
Purpose: regression for flexible-array-like zero-length union member after an aligned union. Key symbols are `union A objects[]; array->objects[k] = objects[k];`; integration is layout and indexed assignment.

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-UnPackedStruct.c`
Purpose: un-packed baseline companion to packed struct tests. Key symbol is `struct MyStruct MS = { tB, 0 };`; useful study contrast with pragma-packed version.

## `sources/llvm-project/clang/test/CodeGen/2007-04-11-InlineAsmStruct.c`
Purpose: checks aggregate outputs from inline asm are accepted. Key symbol is `struct V bar; __asm__ volatile("foo %0\n" : "=r"(bar));`; risk is register constraint coercion for aggregates.

## `sources/llvm-project/clang/test/CodeGen/2007-04-11-InlineAsmUnion.c`
Purpose: same category as previous file but with a union output operand. Important symbol is `union U bar;`; integration is aggregate-operand asm lowering.

## `sources/llvm-project/clang/test/CodeGen/2007-04-11-PR1321.c`
Purpose: layout smoke for many packed 17-bit fields. Key symbol is packed global `x`; integration is type width accumulation across packed fields.

## `sources/llvm-project/clang/test/CodeGen/2007-04-13-InlineAsmStruct2.c`
Purpose: checks passing a struct as an inline-asm input operand produces a call to asm. Key symbol is `__asm__ volatile("foo %0\n" :: "r"(bar));`.

## `sources/llvm-project/clang/test/CodeGen/2007-04-13-InlineAsmUnion2.c`
Purpose: same as previous but for union input operands. Important symbol is union `bar`; risk is aggregate-to-register coercion.

## `sources/llvm-project/clang/test/CodeGen/2007-04-14-FNoBuiltin.c`
Purpose: checks `-fno-builtin` and `-fno-builtin-printf` preserve ordinary calls to `printf`. Key symbol is `foo(const char *msg)`; integration is builtin suppression.

## `sources/llvm-project/clang/test/CodeGen/2007-04-17-ZeroSizeBitFields.c`
Purpose: regression for zero-width bitfields inside non-empty structs. Key symbol is `struct Z { int a:1; int :0; int c:1; } z;`; integration is layout only.

## `sources/llvm-project/clang/test/CodeGen/2007-04-24-VolatileStructCopy.c`
Purpose: verifies copying into a `volatile struct foo *` becomes `llvm.memcpy`. Key function is `copy(volatile struct foo *p, struct foo *q)`.

## `sources/llvm-project/clang/test/CodeGen/2007-04-24-bit-not-expr.c`
Purpose: regression for bitwise-not/xor style pointer mangling via integer casts. Key code is `bar(((void *)((unsigned long)(cd) ^ -1)));`; integration is ptr-int roundtrip handling.

## `sources/llvm-project/clang/test/CodeGen/2007-04-24-str-const.c`
Purpose: compile-only regression around static const aggregate arrays and a simple parser loop. Important symbols are `scan_special[]` and `sb()` advancing `str`; likely guards constant data emission plus loop codegen.

## `sources/llvm-project/clang/test/CodeGen/2007-05-07-PaddingElements.c`
Purpose: checks target-specific struct return layout includes tail padding on AIX but not Linux. Key symbol is `struct s { double d1; int s1; };` and function `foo`; integration is ABI/layout differences.

## `sources/llvm-project/clang/test/CodeGen/2007-05-08-PCH.c`
Purpose: trivial C-header compile smoke for PCH generation. Only code is `main`; integration role is front-end mode support, not semantics.

## `sources/llvm-project/clang/test/CodeGen/2007-05-15-PaddingElement.c`
Purpose: regression ensuring union copy preserves padded subobject data. Important symbols are `struct A`, `struct B`, `union X`, and `check()` returning comparison on copied byte; risk is padding-element loss during copy.

## `sources/llvm-project/clang/test/CodeGen/2007-05-16-EmptyStruct.c`
Purpose: checks pointer-to-empty-struct global is emitted as null pointer. Only symbol is `struct { } *X;`; integration is empty-type global lowering.

## `sources/llvm-project/clang/test/CodeGen/2007-05-29-UnionCopy.c`
Purpose: verifies union assignment lowers via `memcpy`. Important symbols are `union U { struct A a; struct B b; };` and `*u = *v;`.

## `sources/llvm-project/clang/test/CodeGen/2007-06-05-NoInlineAttribute.c`
Purpose: checks `__attribute__((noinline))` prevents inlining under `-O2`. Important symbols are static `bar` and caller `foo`; integration check is presence of a `call` in emitted IR.

## `sources/llvm-project/clang/test/CodeGen/2007-06-15-AnnotateAttribute.c`
Purpose: comprehensive annotation-attribute test for globals, functions, parameters, locals, and attribute arguments. Important symbols are `X`, `foo`, `Y`, `TestStruct`, `main`, and checks for `llvm.global.annotations` and `llvm.var.annotation`; integration role is metadata emission.

## `sources/llvm-project/clang/test/CodeGen/2007-06-18-SextAttrAggregate.c`
Purpose: ABI attribute regression ensuring small integer params keep sign-extension behavior when surrounded by aggregates. Key symbol is `void f(struct s a, char *b, signed char C)` with `i8 signext` check; risk is target-specific calling convention drift.

## `sources/llvm-project/clang/test/CodeGen/2007-07-29-RestrictPtrArg.c`
Purpose: checks `restrict` pointer params become `noalias`. Key function is `foo(int * __restrict myptr1, int * myptr2)`.

## `sources/llvm-project/clang/test/CodeGen/2007-08-01-LoadStoreAlign.c`
Purpose: verifies packed struct field loads/stores use `align 1`. Important symbols are packed `struct p`, globals `t` and `u`, and accesses to `.b`; integration is alignment-sensitive memory ops.

## `sources/llvm-project/clang/test/CodeGen/2007-08-21-ComplexCst.c`
Purpose: compile-only smoke for imaginary constant passed to a function. Key code is `f(1.0i);`; integration is complex literal lowering.

## `sources/llvm-project/clang/test/CodeGen/2007-08-22-CTTZ.c`
Purpose: checks `__builtin_ctzll` lowers to `llvm.cttz.i64` instead of shift loops. Key function is `bork(unsigned long long x)`.

## `sources/llvm-project/clang/test/CodeGen/2007-09-05-ConstCtor.c`
Purpose: smoke test for local aggregate initialized from a `const` scalar. Key symbols are `vcgt`, `struct A a = { vcgt };`, `bar(&a);`; integration is constant propagation into stack init.

## `sources/llvm-project/clang/test/CodeGen/2007-09-12-PragmaPack.c`
Purpose: checks `#pragma pack(push, 1)` affects nested-struct layout size. Important symbols are `foo`, `VERSION`, `bar`, and `barsize()` with `ret i32 18` check.

## `sources/llvm-project/clang/test/CodeGen/2007-09-14-NegatePointer.c`
Purpose: compile-only regression for subtracting a pointer converted to `unsigned int` from zero. Key function is `foo(unsigned char *test)`.

## `sources/llvm-project/clang/test/CodeGen/2007-09-17-WeakRef.c`
Purpose: verifies weakref function-address comparison lowers to a null comparison. Key symbols are external `B`, weakref `A`, static pointer `p = &A`, and `return p != 0;`.

## `sources/llvm-project/clang/test/CodeGen/2007-09-26-Alignment.c`
Purpose: checks local `aligned(16)` variable uses 16-byte stack alignment. Key symbols are local `int x __attribute__((aligned (16))); p(&x);`.

## `sources/llvm-project/clang/test/CodeGen/2007-09-27-ComplexIntCompare.c`
Purpose: regression for comparing returned complex-integer aggregates. Important symbols are `_Complex unsigned short`, global `gs`, `foo()` returning struct `s`, and `abort/exit` use; integration is aggregate return + complex compare semantics.

## `sources/llvm-project/clang/test/CodeGen/2007-09-28-PackedUnionMember.c`
Purpose: smoke test for packed struct containing nested union and partially initialized locals. Important symbols are `struct H`, `events[]`, `hndlr`, `bork(hndlr, events);`; risk is packed union layout/init.

## `sources/llvm-project/clang/test/CodeGen/2007-10-02-VolatileArray.c`
Purpose: checks stores through `volatile int *` stay volatile in IR. Key code is `p[0] = 0;`.

## `sources/llvm-project/clang/test/CodeGen/2007-10-15-VoidPtr.c`
Purpose: compile-only regression for layered pointer arithmetic/casts on `void**`. Key code writes an `unsigned short` through `(&(data[37])[927])`.

## `sources/llvm-project/clang/test/CodeGen/2007-10-30-Volatile.c`
Purpose: warning-clean smoke for operations on volatile pointer and volatile int under `-Werror`. Key symbols are `char * volatile p` and `volatile int cc`; integration is codegen plus diagnostic hygiene.

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-AlignedMemcpy.c`
Purpose: compile-only smoke around zero-initialized local array `int Qux[33] = {0};`. Likely guards aligned memset/memcpy generation though no explicit check is present.

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-CopyAggregateAlign.c`
Purpose: verifies aggregate copy uses the correct natural alignment in allocas and `llvm.memcpy`. Important symbol is `struct A`; checks expect align `2`.

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-ZeroAggregateAlign.c`
Purpose: verifies zero-initializing a stack aggregate uses the right alignment in `llvm.memset`. Key symbol is `struct A` and local `a = {0};`.

## `sources/llvm-project/clang/test/CodeGen/2007-11-28-GlobalInitializer.c`
Purpose: regression for global initializers referencing fields of external arrays via pointer arithmetic. Important symbols are `extern FOO yy[]; int *y = &((yy + 1)->x); void *z = &((yy + 1)->x);`.

## `sources/llvm-project/clang/test/CodeGen/2007-11-29-ArraySizeFromInitializer.c`
Purpose: smoke test that unsized array global gets size from initializer count. Only symbol is `int array[] = {1,2,3,4,5};`.

## `sources/llvm-project/clang/test/CodeGen/2007-12-16-AsmNoUnwind.c`
Purpose: checks inline asm is marked `nounwind`. Key function is `bar(void) { asm (""); }`.

## `sources/llvm-project/clang/test/CodeGen/2008-01-04-WideBitfield.c`
Purpose: regression for 64-bit-wide bitfield packed after a 4-bit field. Important symbol is packed global `x` and accessor `return x.a;`; integration is wide-bitfield load extraction.

## `sources/llvm-project/clang/test/CodeGen/2008-01-07-UnusualIntSize.c`
Purpose: verifies operations on a 33-bit bitfield truncate correctly before arithmetic. Important symbols are `struct s { unsigned long long u33:33; } a,b;` and checked mask `8589934591`; integration is non-power-of-two integer width lowering.

## `sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedBitFields.c`
Purpose: smoke test for packed/aligned double field after a bitfield. Key symbol is `struct x X = { 5, 3.0 }; double foo(void) { return X.v; }`; integration is layout/access.

## `sources/llvm-project/clang/test/CodeGen/2008-01-21-PackedStructField.c`
Purpose: regression for packed fields inside structs and in locals. Important symbols are `struct X`, `struct S2504`, global `x`, and `arg.f = i;`; risk is field alignment lowering.

## `sources/llvm-project/clang/test/CodeGen/2008-01-24-StructAlignAndBitFields.c`
Purpose: compile-only struct layout regression mixing chars, shorts, and a 25-bit bitfield. Only global is `u`; integration is type layout.

## `sources/llvm-project/clang/test/CodeGen/2008-01-25-ByValReadNone.c`
Purpose: attribute-correctness regression ensuring functions with byval struct params are not marked `readonly`/`readnone`. Important symbols are `struct S`, `f(struct S x) __attribute__((const))` mutating `x.A[1]`, `g`, `h`; integration is function-attribute inference.

## `sources/llvm-project/clang/test/CodeGen/2008-01-25-ZeroSizedAggregate.c`
Purpose: broad zero-sized-aggregate ABI/layout regression. Important symbols are zero-sized bitfield-only structs `S2411`, `S2525`, empty structs, address-of-zero-sized field in `struct Y`, and comments about dropping zero-sized args; integration is ABI edge handling.

## `sources/llvm-project/clang/test/CodeGen/2008-01-28-PragmaMark.c`
Purpose: smoke test for `#pragma mark` being accepted under `-Werror`. Only live symbol is `int i;`; integration is preprocessor/directive handling.

## `sources/llvm-project/clang/test/CodeGen/2008-01-28-UnionSize.c`
Purpose: compile-only regression for nested packed anonymous unions/structs representing a wireless header. Important symbols are `bcm43xx_plcp_hdr6`, `bcm43xx_txhdr`; risk is packed anonymous aggregate sizing.

## `sources/llvm-project/clang/test/CodeGen/2008-02-07-bitfield-bug.c`
Purpose: regression for bitfield following a 3-byte char array. Key symbol is `struct test { char a[3]; unsigned char b:1; }; t->b = 1;`; integration is offset computation.

## `sources/llvm-project/clang/test/CodeGen/2008-02-08-bitfield-bug.c`
Purpose: minimal compile-only bitfield layout regression. Important symbols are two 1-bit unsigned fields and global pointer `t`.

## `sources/llvm-project/clang/test/CodeGen/2008-02-26-inline-asm-bug.c`
Purpose: checks inline asm operand numbering emits `$0,$1` style assembly text after IR->asm path. Key code is `asm("%0,%1": "=r" (d1) : "r" (d2));`.

## `sources/llvm-project/clang/test/CodeGen/2008-03-03-CtorAttrType.c`
Purpose: verifies functions marked `constructor` populate `llvm.global_ctors`. Important symbols are `foo` and `bar`.

## `sources/llvm-project/clang/test/CodeGen/2008-03-05-syncPtr.c`
Purpose: checks pointer-typed legacy `__sync_*` atomics on AArch64 lower to correct atomic IR. Important functions are `foo`-`foo6` using `cmpxchg` and `atomicrmw`; integration is builtin lowering for pointer operands.

## `sources/llvm-project/clang/test/CodeGen/2008-03-24-BitField-And-Alloca.c`
Purpose: optimization-sensitive regression ensuring complex bitfield union access does not introduce unnecessary allocas/stores. Important symbols are enums, union `Key`, `foo(const Key iospec, int* ret)`, and `bar(unsigned long long)`; integration spans frontend bitfield mapping and optimizer friendliness.

## `sources/llvm-project/clang/test/CodeGen/2008-03-26-PackedBitFields.c`
Purpose: compile-only regression for a packed bitfield attached to a `long double`-containing struct. Key symbol is `struct S1757 x;`.

## `sources/llvm-project/clang/test/CodeGen/2008-04-08-NoExceptions.c`
Purpose: checks emitted IR function attributes do not incorrectly propagate `nounwind` to a normal call when exceptions are enabled/possible. Key symbols are `f()` and `g()`; integration is function/call-site attribute modeling.

## `sources/llvm-project/clang/test/CodeGen/2008-05-06-CFECrash.c`
Purpose: compile-only regression for pure inline function with missing return in one path. Key symbols are `g()` and `f(int k) { k = g(); }`; risk is optimizer/frontend crash.

## `sources/llvm-project/clang/test/CodeGen/2008-05-12-TempUsedBeforeDef.c`
Purpose: regression for loop codegen with volatile decrementing control and boolean expression arguments. Important symbols are globals `foo`, `bar`, volatile `baz`, local `qux`, and `bork(bar && foo, qux);`.

## `sources/llvm-project/clang/test/CodeGen/2008-05-19-AlwaysInline.c`
Purpose: checks `always_inline` static inline function leaves no out-of-line symbol. Key symbol is `sabrina`; integration is inlining/linkage behavior.

## `sources/llvm-project/clang/test/CodeGen/2008-07-17-no-emit-on-error.c`
Purpose: ensures LLVM bitcode is not emitted when compilation errors occur. Key config uses `%t1.bc`, `PASS` macro, and failing expression `*10;`; integration spans frontend error handling and build artifact suppression.

## `sources/llvm-project/clang/test/CodeGen/2008-07-21-mixed-var-fn-decl.c`
Purpose: checks mixed variable/function declaration syntax emits only globals for actual variables. Important symbols are `g0`, `f0`, `f1`, `g1`; integration is declarator parsing to IR entities.

## `sources/llvm-project/clang/test/CodeGen/2008-07-22-bitfield-init-after-zero-len-array.c`
Purpose: regression for initializing a bitfield after a zero-length array member. Important symbol is global `yv7`; check inspects explicit LLVM aggregate layout with trailing zeroed padding.

## `sources/llvm-project/clang/test/CodeGen/2008-07-22-packed-bitfield-access.c`
Purpose: compile-only regression for access to a packed 32-bit bitfield after a 16-bit field. Key local struct `foo` and assignment `x.b = 0x56789abcL`; risk is packed load/store width.

## `sources/llvm-project/clang/test/CodeGen/2008-07-29-override-alias-decl.c`
Purpose: checks weak alias declarations resolve calls through the alias, not a bogus forward declaration. Important symbols are `x`, alias `f`, caller `h`; integration is alias symbol emission.

## `sources/llvm-project/clang/test/CodeGen/2008-07-30-implicit-initialization.c`
Purpose: verifies omitted initializer elements are implicitly zeroed and optimized away to direct `ret i32 0`. Important symbols are `struct s0`, `f0`, `f1`, `f2`.

## `sources/llvm-project/clang/test/CodeGen/2008-07-30-redef-of-bitcasted-decl.c`
Purpose: regression for tentative array definition later completed with a real definition without leaving dangling bitcast mappings. Important symbols are tentative `char s[];`, definition `char s[5] = "hi";`, `bar`, and `foo`; integration is global declaration replacement.

## `sources/llvm-project/clang/test/CodeGen/2008-07-31-asm-labels.c`
Purpose: comprehensive asm-label test for functions and globals, declarations vs definitions, and overloading-like redecls. Important symbols are `pipe` asm-renamed to `_thisIsNotAPipe`, `g0 asm("_renamed")`, and functions `f0`-`f2`; integration is symbol naming/linkage.

## `sources/llvm-project/clang/test/CodeGen/2008-07-31-promotion-of-compound-pointer-arithmetic.c`
Purpose: regression for pointer arithmetic with mixed integer promotions yielding consistent results. Important functions are `f0`, `f1`, `f2`; integration is pointer arithmetic typing and optimization.

## `sources/llvm-project/clang/test/CodeGen/2008-08-04-void-pointer-arithmetic.c`
Purpose: compile-only smoke for `void*` subtraction returning `int`. Key function is `f0(void *a, void *b) { return a - b; }`; integration is GNU extension lowering.

## `sources/llvm-project/clang/test/CodeGen/2008-08-07-AlignPadding1.c`
Purpose: detailed global-initializer test ensuring explicit zeroinitializer padding is inserted between and within aligned array elements. Important symbols are `PyGC_Head`, `gc_generation`, macro `GEN_HEAD`, and global `generations[3]`; integration is constant layout with padding bytes.

## `sources/llvm-project/clang/test/CodeGen/2008-08-07-AlignPadding2.c`
Purpose: companion test ensuring no unnecessary padding zeroinitializers are inserted between array elements in a naturally compact case. Important symbol is `const OptionDef options[]`; study note is contrast with previous padding-heavy case.

## `sources/llvm-project/clang/test/CodeGen/2008-08-07-GEPIntToPtr.c`
Purpose: regression for constant offset calculation across int-to-ptr/pointer arithmetic folded into a char constant. Key symbol is `const struct A Foo = { ... }`; check expects `i8 1`.

## `sources/llvm-project/clang/test/CodeGen/2008-08-19-cast-of-typedef.c`
Purpose: compile-only regression for casting an array-typed typedef member to `long`. Important symbols are typedef `T[4]`, `struct s`, and `bar((long) x->f0);`; integration is array decay/cast handling.

## `sources/llvm-project/clang/test/CodeGen/2008-09-03-WeakAlias.c`
Purpose: duplicate weakref active-check regression, same behavior as 2007-09-17. Important symbols are weakref `A`, target `B`, static pointer `p`; integration is null comparison on weak aliases.

## `sources/llvm-project/clang/test/CodeGen/2008-09-22-bad-switch-type.c`
Purpose: regression for switch case labels formed from relational expressions cast to `unsigned long long`. Key function `f0` contains six such switches; risk is case constant typing and folding.

## `sources/llvm-project/clang/test/CodeGen/2008-10-13-FrontendCrash.c`
Purpose: compile-only crash regression from a complex expression involving undeclared helper calls/macros in C89 mode. Only visible function is `func_48`; study note is this is purely robustness-oriented.

## `sources/llvm-project/clang/test/CodeGen/2008-10-30-ZeroPlacement.c`
Purpose: layout regression for empty unions and aligned zero-length arrays inside a struct. Important symbol is `struct S2045 s2045;`; integration is placement/size of zero-sized members.

## `sources/llvm-project/clang/test/CodeGen/2008-11-02-WeakAlias.c`
Purpose: checks `__attribute__((weak, alias("native_init_IRQ")))` emits weak alias linkage. Key symbols are `init_IRQ` and `native_init_IRQ`.

## `sources/llvm-project/clang/test/CodeGen/2008-11-08-InstCombineSelect.c`
Purpose: optimization-oriented compile regression for a mixed boolean/arithmetic condition assigning `g_434`. Important symbols are globals `g_187`, `g_204`, `g_434`, and `func_89`; integration is valid IR under `-O2`.

## `sources/llvm-project/clang/test/CodeGen/2008-12-23-AsmIntPointerTie.c`
Purpose: checks tied inline-asm operands between pointer input and integer output on LP64. Key code is `"=r"(a): "0"(b)`; risk is operand coercion/type tie handling.

## `sources/llvm-project/clang/test/CodeGen/2009-01-05-BlockInlining.c`
Purpose: verifies block literals/descriptors are emitted as internal constants so optimizers can inline through them. Important symbols are `fun`, `block`, `block_inline`, and checks on `@__block_descriptor_tmp*`; integration spans Clang blocks runtime lowering and optimization friendliness.

## `sources/llvm-project/clang/test/CodeGen/2009-01-21-InvalidIterator.c`
Purpose: large debug-info/codegen robustness regression with many ELF/unwind structs and incomplete types. Important symbols are `dl_phdr_info`, `object`, `dwarf_fde`, `frame_hdr_cache`, and `_Unwind_IteratePhdrCallback`; integration is “do not crash” coverage for complex incomplete nested types.

## `sources/llvm-project/clang/test/CodeGen/2009-02-13-zerosize-union-field.c`
Purpose: checks size/alignment of unions with zero-width aligned fields on i686 Darwin. Important typedefs are `a` and `b`, runtime `printf` of `sizeof`/`__alignof__`; integration is zero-sized field ABI layout.

## `sources/llvm-project/clang/test/CodeGen/2009-03-01-MallocNoAlias.c`
Purpose: verifies `__attribute__((malloc))` causes `noalias` on return. Key function is `foo(void) { return 0; }`.

## `sources/llvm-project/clang/test/CodeGen/2009-03-08-ZeroEltStructCrash.c`
Purpose: regression for zero-length array inside union inside struct. Important symbols are `struct Union`, `contents.zero_arr`, `Foo`, `Bar`; integration is zero-element member addressability.

## `sources/llvm-project/clang/test/CodeGen/2009-03-22-increment-bitfield.c`
Purpose: optimization regression for incrementing a bitfield of a compound literal. Key code is `++(struct x {unsigned x : 2;}){3}.x;`; check expects folded `ret i32 0`.

## `sources/llvm-project/clang/test/CodeGen/2009-04-28-UnionArrayCrash.c`
Purpose: compile-only regression for array of unions with designated initializers and global pointer to first element. Important symbols are `arr[]` and `P = &arr[0];`.

## `sources/llvm-project/clang/test/CodeGen/2009-05-04-EnumInreg.c`
Purpose: ABI regression ensuring enum arguments use `inreg` under i686 Darwin `-mregparm 3`. Key symbol is `enum kobject_action action` in `kobject_uevent`.

## `sources/llvm-project/clang/test/CodeGen/2009-05-22-callingconv.c`
Purpose: checks combined `regparm(3)` and `stdcall` on a K&R-style function preserve x86 stdcall call lowering. Important symbol is `re_string_construct`; integration is calling convention emission.

## `sources/llvm-project/clang/test/CodeGen/2009-05-28-const-typedef.c`
Purpose: smoke test for typedef-applied `const` on struct values returned from a function. Important symbols are `something`, `const_something`, `fail()`, and local `R`; integration is qualifier handling on aggregate temporaries.

## `sources/llvm-project/clang/test/CodeGen/2009-06-01-addrofknr.c`
Purpose: verifies taking the address of a K&R-defined function is accepted, with expected deprecation warning only. Important symbols are `struct funcptr`, `func`, and assignments `fp.func = &func; fp.func = func;`.

## `sources/llvm-project/clang/test/CodeGen/2009-06-14-HighlyAligned.c`
Purpose: compile-only regression for very highly aligned static globals. Key symbol is `highly_aligned __attribute__((aligned(4096)))`.

## `sources/llvm-project/clang/test/CodeGen/2009-06-14-anonymous-union-init.c`
Purpose: checks initialization/layout of structs containing anonymous unions, including truly empty ones and target-specific empty-struct representation. Important symbols are `sysfs_root` and `foo`; integration is constant layout on Linux vs MSVC.

## `sources/llvm-project/clang/test/CodeGen/2009-06-18-StaticInitTailPadPack.c`
Purpose: compile-only regression for packed structs nested in constant globals with tail padding. Important symbols are `Bar`, `Baz`, `Qux`, and `const struct Qux Bork`; risk is padding treatment under `#pragma pack(2)`.

## `sources/llvm-project/clang/test/CodeGen/2009-07-14-VoidPtr.c`
Purpose: smoke test for taking the address of an `extern void` symbol into a `void*` global. Key symbol is `bar = &foo;`; integration is symbol pointer constant emission.

## `sources/llvm-project/clang/test/CodeGen/2009-07-15-pad-wchar_t-array.c`
Purpose: checks local fixed-size `wchar_t` array initialization from `L"\0"` pads correctly. Important code is `wchar_t _sqlState[6] = { L"\0" };`; integration is wide-char array zero fill.

## `sources/llvm-project/clang/test/CodeGen/2009-07-22-StructLayout.c`
Purpose: compile-only regression for packed USB descriptor struct with designated initializers and section attribute. Important symbol is static `ecm_desc`; integration is packed layout plus designated init.

## `sources/llvm-project/clang/test/CodeGen/2009-08-14-vararray-crash.c`
Purpose: regression for nested typedefs of VLAs and dereferencing a pointer to them. Important symbols are `typedef unsigned char imgrow[rb]; typedef imgrow img[rb]; const img *br; (*br)[y];`.

## `sources/llvm-project/clang/test/CodeGen/2009-09-24-SqrtErrno.c`
Purpose: ensures `-fmath-errno` prevents replacement of `sqrtf` with `llvm.sqrt` or `readonly` assumptions. Key function is `foo(float X)` calling declared `sqrtf`.

## `sources/llvm-project/clang/test/CodeGen/2009-10-20-GlobalDebug.c`
Purpose: debug-info regression for local static vs global variables under LTO-style IR emission. Important symbols are `global`, function-local `static int localstatic;`, and `DIGlobalVariableExpression` checks without linkage names.

## `sources/llvm-project/clang/test/CodeGen/2009-12-07-BitFieldAlignment.c`
Purpose: checks bitfield accesses in a struct use the containing object’s natural alignment. Key symbol is `a->e = 0;` in `struct S`; checks expect aligned load/store at 4 bytes.

## `sources/llvm-project/clang/test/CodeGen/2010-01-13-MemBarrier.c`
Purpose: verifies `__sync_lock_test_and_set` lowers to `atomicrmw xchg ... seq_cst`. Key function is `t(uint32_t *ptr, uint32_t val)`.

## `sources/llvm-project/clang/test/CodeGen/2010-02-18-Dbg-VectorType.c`
Purpose: debug-info check for vector typedefs. Important symbol is `typedef float float4 __attribute__((vector_size(16)));`; integration is DWARF type emission.

## `sources/llvm-project/clang/test/CodeGen/2010-03-09-DbgInfo.c`
Purpose: regression ensuring globals with octal initializers still get `DIGlobalVariable` metadata. Key symbol is `unsigned char ctable1[1] = { 0001 };`.

## `sources/llvm-project/clang/test/CodeGen/2010-05-26-AsmSideEffect.c`
Purpose: checks ARM inline asm with register variable output emits side-effectful asm call correctly. Key symbol is `register int w0 asm ("0");` and `asm ("ldr %0, [%1]": "=r"(w0): "r"(src));`.

## `sources/llvm-project/clang/test/CodeGen/2010-06-11-SaveExpr.c`
Purpose: compile-only regression for VLA-based cast using a saved scalar expression. Key code is `((char (*)[t]) a)[0][0] = 0;`; integration is save-expression handling in array types.

## `sources/llvm-project/clang/test/CodeGen/2010-06-17-asmcrash.c`
Purpose: checks inline asm register allocation/comments on x86_64 external-asm path. Important symbols are parameters `h`, `pixels`, `block`, `line_size` and checked comment `# %ecx %rsi %rdi %rdx`; integration spans non-integrated assembler output.

## `sources/llvm-project/clang/test/CodeGen/2010-07-14-overconservative-align.c`
Purpose: regression for not over-inflating alignment due to an aligned anonymous substruct. Key symbol is `struct s` and `s->word = 0;`; check expects an 8-byte aligned pointer load only where warranted.

## `sources/llvm-project/clang/test/CodeGen/2010-07-14-ref-off-end.c`
Purpose: regression for bitfield/byte extraction off array element without off-by-one GEPs. Important symbols are `struct T`, stack array `s[1]`, function `f`, and runtime main check.

## `sources/llvm-project/clang/test/CodeGen/2010-08-12-asm-aggr-arg.c`
Purpose: ensures matching inline-asm input/output constraints work with small aggregate values coerced as integers. Key symbols are `struct wrapper` and `__asm__("xyz" : "=r" (w) : "0" (w));`.

## `sources/llvm-project/clang/test/CodeGen/2010-12-01-CommonGlobal.c`
Purpose: compile-only regression for common-linkage `const` global declared extern then tentatively defined. Key symbol is `kABSourceTypeProperty`; integration is unusual common+const global handling.

## `sources/llvm-project/clang/test/CodeGen/2011-02-21-DATA-common.c`
Purpose: smoke test for placing a static array in section `"__DATA, __common"`. Key symbol is `rtxc_log_A[4]`; integration is section attribute emission.

## `sources/llvm-project/clang/test/CodeGen/2011-03-02-UnionInitializer.c`
Purpose: compile-only regression for initializing a union whose first member is an unnamed bitfield. Key symbol is `u17_017 = {17.17};`; risk is first-meaningful-member selection.

## `sources/llvm-project/clang/test/CodeGen/2011-03-08-ZeroFieldUnionInitializer.c`
Purpose: compile-only regression for const initializer through anonymous packed empty struct inside a union. Important symbol is `const fenv_t _FE_DFL_ENV = {{{ 0, 0, 0, 0 }}};`; integration is zero-sized anonymous member init robustness.

## `sources/llvm-project/clang/test/CodeGen/2011-03-31-ArrayRefFolding.c`
Purpose: regression for folding `(cfun + 0)` in a null check without losing pointer semantics. Important symbol is `extern struct t *cfun;`; check expects `icmp ne ptr`.

## `sources/llvm-project/clang/test/CodeGen/24-bit.c`
Purpose: ABI regression for passing a union containing bitfields/shorts as an argument. Important symbol is static union `ibt15`; check expects a 32-bit load before calling `callee_ibt0f`.

## `sources/llvm-project/clang/test/CodeGen/64bit-swiftcall.c`
Purpose: extensive ABI test for `swiftcall`/`swiftasynccall`, indirect results, context/error parameters, aggregate/vector coercions, and type-merging across many structures/unions. Important configuration includes macros `SWIFTCALL`, `OUT`, `ERROR`, `CONTEXT`, dozens of `TEST(TYPE)` instantiations, and exact IR checks for `swiftself`, `swifterror`, `sret`, and coercions; integration role is frontend ABI lowering for Swift interop; risk is very high-value because many subtle aggregate/vector cases are encoded here.

## `sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed-assembly.c`
Purpose: assembly-level AArch64 ABI test for stack alignment/copy placement of packed, aligned, and pragma-packed structs containing NEON vectors. Important symbols are the six struct variants, paired named/variadic functions, `init`, and stack load/store pattern checks like `ldr q1, [sp, #16]` vs `ldur q1, [sp, #8]`; integration is backend-visible ABI layout.

## `sources/llvm-project/clang/test/CodeGen/AArch64/ABI-align-packed.c`
Purpose: IR-level companion to the previous AArch64 ABI test, checking `alignstack`, by-value coercions, and stores with correct alignments/TBAA. Important symbols are the same struct families plus detailed `CHECK-LABEL` blocks; study note is this file explains the natural vs adjusted alignment rules directly in comments.

## `sources/llvm-project/clang/test/CodeGen/AArch64/args-hfa.c`
Purpose: checks AArch64/Darwin HFA argument lowering for structs containing float/double arrays with varying explicit alignment. Important symbols are `S0`-`S3`, functions `f0`-`f3` and callers; integration is PCS differences in `alignstack` and coercion forms.

## `sources/llvm-project/clang/test/CodeGen/AArch64/args.cpp`
Purpose: broader AArch64 argument ABI test covering empty structs, super-empty GNU extensions, variadics, aligned structs, base classes, packed structs, and Darwin vs AAPCS vs C/C++ mode differences. Important symbols are `Empty`, `SuperEmpty`, `SortOfEmpty`, `S`, `S16`, `SF16`, `SB16`, `SP`, `SP16`; integration role is nuanced calling-convention classification.

## `sources/llvm-project/clang/test/CodeGen/AArch64/arguments-hfa-v3.c`
Purpose: checks Darwin AArch64 handling of HFA-like aggregates built from 3-lane vectors, including mixed aggregate cases. Important symbols are `HFAv3`, `MixedHFAv3`, `test`, `test_mixed`; risk is unusual vector-type coercion.

## `sources/llvm-project/clang/test/CodeGen/AArch64/atomic-ops-float-check-minmax.c`
Purpose: verifies new floating-point atomic min/max builtins lower to `atomicrmw fmax/fmin` plus `llvm.maxnum`/`llvm.minnum` post-processing for fetch semantics across `double`, `float`, `_Float16`, and `__bf16`. Important function is `test_minmax_postop`; integration is AArch64 atomic builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/attr-fp8-function.c`
Purpose: checks FP8-related AArch64 intrinsics and their memory-effect attributes. Important symbols are `vcvtq_mf8_f16_fpm`, `svcvtlt2_f16_mf8_fpm`, `svmlalltt_lane_f32_mf8_fpm`, and declarations of `llvm.aarch64.*`; integration role is intrinsic selection plus correct `memory(inaccessiblemem: read/write)` attributes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/attr-mode-complex.c`
Purpose: verifies GNU `mode(...)` attributes on complex typedefs map to correct argument/return IR types on AArch64. Important symbols are `c16a`-`c64b` and functions `c16_test`, `c32_test`, `c64_test`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/attr-mode-float.c`
Purpose: companion test for scalar float `mode(...)` typedefs. Important symbols are `f16a`-`f64b`, global `tmp`, and functions `f16_test`, `f32_test`, `f64_test`; integration is mode-based type lowering.

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-dotprod-intrinsics.c`
Purpose: extensive NEON BF16 intrinsic lowering test for dot-product, matrix multiply, and lane forms. Important symbols are functions `test_vbfdot_*`, `test_vbfmmlaq_f32`, `test_vbfmlalbq_*`, `test_vbfmlaltq_*`, and checks for `llvm.aarch64.neon.*`; integration is Arm intrinsic builtin mapping.

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-getset-intrinsics.c`
Purpose: checks basic BF16 vector construction/combine/set-lane intrinsics lower to simple bitcasts/shuffles/insertelement. Important functions are `test_vcreate_bf16`, `test_vcombine_bf16`, `test_vset_lane_bf16`, `test_vsetq_lane_bf16`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-lane-intrinsics.c`
Purpose: verifies BF16 lane-copy intrinsics on little- and big-endian AArch64 emit correct extract/insert and byte-order shuffles. Important functions are `test_vcopy*_bf16_*`; integration is endianness-sensitive vector lane semantics.
