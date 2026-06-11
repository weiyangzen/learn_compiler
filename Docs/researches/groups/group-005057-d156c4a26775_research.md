## `sources/llvm-project/clang/test/CIR/CodeGen/ctor-try-body.cpp`
Verifies that a constructor `try` body wraps base construction, member initialization, and body statements in one CIR `cir.try` region for `HasThings : Base`, with EH cleanup via `cir.begin_catch`/`cir.end_catch` and `__cxa_*` in lowered LLVM. Main risk is ABI-sensitive EH shape drift: the test explicitly tolerates LLVM/OGCG differences in normal catch lowering and focuses on preserving the constructor-init/body-in-try structure.

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor.cpp`
Broad constructor-lowering matrix for CIR: C1/C2 emission, variadic constructors, delegating constructors, member/base initialization, union-field initialization, and multiple inheritance base offsets. The visible gap is constructor alias support (`-mconstructor-aliases`) being NYI here; study the `cir.base_class_addr`, `cir.get_member`, and delegating-call patterns because they are the ABI-relevant anchors.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-abi-lowering-string-array.cpp`
Regression test for a CXX ABI lowering crash when a record mixes a pointer-to-data-member field and a sibling char array initialized from a string literal. Important symbols are `S::pm`, `S::buf`, and global `g`; the ABI-sensitive point is that the member pointer becomes the integer constant `4` while the string literal still lowers to a padded array initializer.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-conversion-operators.cpp`
Checks conversion-operator lowering for inline and out-of-line `operator int()`, including callsites in `test()` and linkage differences (`linkonce_odr` for the inline case). Integration role is to prove CIR and LLVM agree on the ordinary direct-call path for user-defined conversions; the main subtlety is bool/return storage conventions versus OGCG’s more direct returns.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-default-init.cpp`
Covers defaulted constructors with brace-or-equal initializers for scalars, aggregates, arrays, `_Complex`, and bitfields under `-mconstructor-aliases`. Important mechanics are CIR’s explicit zero/value stores, array fill loops, and `cir.set_bitfield`; risk areas are loop-shape differences from OGCG and ABI-sensitive handling of complex and bitfield storage.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-rewritten-binary-operator.cpp`
Tests C++20 rewritten `!=` generation from `operator==` by expecting a call to `HasOpEq::operator==` followed by `cir.not`. Integration-wise this is a semantic-lowering check rather than an ABI one, but the bool representation boundary (`!cir.bool` vs LLVM `i1`/stored `i8`) is the main detail to watch.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-special-member-attr.cpp`
Validates CIR `special_member<...>` annotations for trivial and non-trivial copy/move/default ctor, assignment, and dtor cases. `Flub` exercises trivial inline-copy paths (`cir.copy` and module-level trivial assignment decls), while `Foo` checks that emitted functions are tagged correctly; the risk is misclassification between inlined trivial operations and explicit special-member emission.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx-traits.cpp`
Confirms builtin expression/type/array trait queries fold to constants before or during CIR emission. Important symbols are `__is_lvalue_expr`, `__is_enum`, `__is_same`, `__is_constructible`, `__array_rank`, and `__array_extent`; the integration role is compile-time semantic folding, with little runtime risk beyond keeping constant values and types stable.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx23-explicit-object-member.cpp`
Exercises C++23 explicit-object member functions, showing that `self` is a real AST parameter with no implicit `this`, while ordinary members still prepend `this`. The key study point is the `_ZNH...` mangling and the local-decl-map correctness for `self.base`; risk is misrouting explicit-object methods through implicit-`this` codepaths.

## `sources/llvm-project/clang/test/CIR/CodeGen/cxx2b-static-call-operator.cpp`
Covers C++23 static `operator()` and `operator[]`, including named objects, temporaries, returned temporaries, qualified calls, member-call syntax, and static lambdas. The integration role is to ensure these are emitted as ordinary static calls with no `this` argument while still preserving side effects of the object expression; the main risk is dispatcher confusion between operator-call and member-call lowering paths.

## `sources/llvm-project/clang/test/CIR/CodeGen/default-func-attrs-cmd-line.cpp`
Tests propagation of `-default-function-attr` CLI options into both CIR function definitions and callsites, and into emitted LLVM attributes. Important configuration is mixed bare and key/value attrs (`just_key`, `key=value`, `key-2=1`); risk is mostly attr parsing, quoting, or ordering drift.

## `sources/llvm-project/clang/test/CIR/CodeGen/defaultarg.cpp`
Checks callsite materialization of default arguments for a referenced scalar (`bar(const int &i = 42)`) and a constructor default parameter (`S(int n = 2)`). The visible ABI-relevant detail is temporary storage for the reference default and direct constant argument passing for the ctor call.

## `sources/llvm-project/clang/test/CIR/CodeGen/deferred-defs.cpp`
Validates deferred global emission: only referenced extern/internal globals or actual definitions should appear in CIR. `usedExternal`, `usedInternal`, and `locallyDefined` are the kept symbols; the main risk is emitting unused declarations like `unusedExternal` or the typo’d unnamed-namespace `unsedInternal`.

## `sources/llvm-project/clang/test/CIR/CodeGen/deferred-fn-defs.cpp`
Same idea for functions: emit only the called extern decl, used internal function, and used inline member function. The key integration point is pruning bodies for `externNotCalled`, `internalNotCalled`, and `inlineNotCalled` while still producing declarations where needed.

## `sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor-exceptions.cpp`
Targets delegating-constructor EH cleanup with a non-trivial destructor and exceptions enabled, and documents a current CIR NYI path (`emitDelegatingCXXConstructorCall: exception`). The checked IR shows the intended model: delegated ctor call first, then `mayThrow()` inside a cleanup scope that destroys `HasDtor` on unwind; risk is explicitly known and front-and-center.

## `sources/llvm-project/clang/test/CIR/CodeGen/delegating-ctor.cpp`
Tests ordinary delegating constructors plus two ABI-heavy cases: defaulted zeroing behavior and virtual-base/VTT constructor setup for `Derived`. Important symbols are the zero-store for `DelegatingWithZeroing` and the explicit vptr/VTT/address-point logic; risks include FIXME’d zero-init handling and sensitivity to constructor ordering between CIR and OGCG.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-aligned.cpp`
Checks that `delete p` selects aligned deallocation for over-aligned C++17 types, either global (`_ZdlPvmSt11align_val_t`) or class-specific (`B::operator delete(void*, align_val_t)`). Important constants are object size `512` and alignment `32`; the main risk is ABI-dependent size/alignment selection and overload resolution among distracting delete forms.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array-throwing-dtor.cpp`
Detailed before/after CXX ABI lowering test for `delete[]` when the element destructor may throw. It proves `cir.delete_array` expands into cookie reads, reverse destruction loops, EH cleanup loops, terminate-on-second-throw behavior, and a final sized delete call; this is one of the highest-risk control-flow/ABI tests in the set.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array-unsized-dtor.cpp`
Verifies that unsized `operator delete[]` still uses an array cookie when element destruction is non-trivial, because element count is needed for the reverse destructor loop. The ABI-sensitive pieces are cookie address math (`-8`), reverse iteration, and calling `_ZdaPv` with only the allocation pointer.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-array.cpp`
General `delete[]` coverage for trivial arrays, class-specific unsized/sized delete overloads, and arrays with element destructors. The file’s integration role is to show how pre-lowering `cir.delete_array` metadata turns into either direct delete calls or cookie+loop+size computation; main risks are operator-selection correctness and cookie/size math.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete-destroying.cpp`
Exercises C++20 destroying delete, where the operator delete takes over destruction and deallocation. `S` checks direct destroying-delete calls with no separate dtor emission, while `V` checks virtual dispatch through the deleting-dtor vtable slot; the main ABI wrinkle is that OGCG elides the empty `destroying_delete_t` tag at the call ABI level while CIR keeps it explicit.

## `sources/llvm-project/clang/test/CIR/CodeGen/delete.cpp`
Single-object delete coverage: class-specific sized delete, delete inside a destructor (`Container::~Container()`), and virtual deleting-destructor dispatch. Key study points are cleanup ordering (destroy then deallocate), selection of `_ZdlPvm`, and vtable slot `1` for virtual deletion; risk is mostly around cleanup-scope construction and precise delete-function choice.

## `sources/llvm-project/clang/test/CIR/CodeGen/derived-to-base.cpp`
Basic derived-to-base address adjustments for calls, parameter passing, returns, and volatile member access. `cir.base_class_addr` is the core symbol throughout, and the file’s role is to prove CIR can form base subobject pointers consistently; note the inline TODO that constructors are only present because base zero-init is still missing.

## `sources/llvm-project/clang/test/CIR/CodeGen/destructors.cpp`
Tests D1/D2 destructor emission for out-of-line destructors, suppression of an inline destructor that is never odr-used, and reverse destruction of array elements. Important symbols are `out_of_line_destructor`, `inline_destructor`, and `array_element`; the main risk is over-emission of unused inline dtors or incorrect reverse-order cleanup generation.

## `sources/llvm-project/clang/test/CIR/CodeGen/devirtualize.cpp`
Checks when CIR can devirtualize calls: direct calls for final-class destructor/method cases, but vtable dispatch for covariant returns or cross-class/multi-base cases. The integration role is optimizer-adjacent semantic lowering at `-O0`, with the main risk being over-aggressive devirtualization when ABI-adjusted return or base identity differs.

## `sources/llvm-project/clang/test/CIR/CodeGen/dlti.c`
Validates DLTI data layout emission for little-endian x86_64 CIR modules. The important configuration is the `#dlti.dl_spec` payload for integer widths, pointer address spaces, float widths, stack alignment, and `"little"` endianness; breakage here would affect many downstream layout-dependent tests.

## `sources/llvm-project/clang/test/CIR/CodeGen/dlti_be.c`
Big-endian counterpart of the DLTI layout test for `aarch64_be-linux-gnu`. The key study point is that some integer entries carry different ABI/preferred alignment vectors and the module endianness flips to `"big"`; risk is target-registration and backend-layout drift.

## `sources/llvm-project/clang/test/CIR/CodeGen/dso-local.c`
Large option-matrix test for when CIR’s LLVM emission marks globals and functions `dso_local` under static, PIE, shared, direct-access, and `-fno-plt` modes. Important symbols are `baz`, `import_var`, `weak_bar`, `bar`, `foo`, `import_func`, and `zed`; note the explicit comment that CIR intentionally differs from classic codegen for function declarations.

## `sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias-prev-decl.cpp`
Regression for destructor aliasing when a callsite forces a prior declaration of the complete destructor before the definition appears. The core behavior is that `B::~B` ends with `D1` aliased to `D2`, and `baz()` still calls `D1`; risk is declaration replacement ordering.

## `sources/llvm-project/clang/test/CIR/CodeGen/dtor-alias.cpp`
Checks normal destructor aliasing (`B`: `D1 -> D2`) and the separate RAUW path for an inline trivial destructor (`Struk`) where only `D2` remains. Integration-wise this is about symbol canonicalization and callsite stability, with the risk split between alias emission and direct call rewriting.

## `sources/llvm-project/clang/test/CIR/CodeGen/dtors.cpp`
Wide destructor/lifetime regression file covering temporary destruction, short-circuit expression cleanups, nested-member destruction, base-subobject destruction, condition temporaries, and virtual-base D1 vs D2 semantics. Important symbols are `A/B/C/D/E/F/G/VirtualBase/Derived`; the highest-risk areas are cleanup ordering in `||`/`&&`, reload-after-cleanup behavior, and VTT-driven virtual-base destructor emission.

## `sources/llvm-project/clang/test/CIR/CodeGen/dumb-record.cpp`
Uses `-fdump-record-layouts` to verify CIR record-layout computation and dumped metadata for ordinary structs, empty structs, and ordered bitfields. Key output is `CIRecordLayout`, `CIR Type`, `IsZeroInitializable`, and explicit `CIRBitFieldInfo`; risk is layout/offset drift rather than codegen flow.

## `sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast-exact.cpp`
Optimized dynamic-cast lowering for exact/always-known cases, avoiding `__dynamic_cast` in favor of direct vptr equality tests and fixed offsets. Important symbols are `Derived final`, `B final : Offset, A`, `__cxa_bad_cast`, and the hard-coded `-8` secondary-base adjustment; this is highly ABI-sensitive and only valid when exact-type reasoning holds.

## `sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast.cpp`
General dynamic-cast lowering around the `cir-cxxabi-lowering` pass. Before lowering it uses `cir.dyn_cast` plus `#cir.dyn_cast_info`; after lowering it either calls `__dynamic_cast`, computes complete-object pointers from vtable metadata, or calls `__cxa_bad_cast`, and it explicitly guards against emitting const-qualified RTTI symbols.

## `sources/llvm-project/clang/test/CIR/CodeGen/embed-expr.c`
C23 `#embed` regression showing constant aggregate initialization via a private global copy when all elements are constant, and direct element stores when mixed with non-constant expressions. The visible embedded byte is `47` from `__FILE__`; the integration role is frontend-to-CIR expansion rather than backend ABI.

## `sources/llvm-project/clang/test/CIR/CodeGen/empty-union.c`
C-mode empty union layout test. CIR models `union Empty {}` and aligned variants as zero-member records with no padding, while allocas still carry ABI alignment; the risk is keeping C behavior distinct from the padded C++ model.

## `sources/llvm-project/clang/test/CIR/CodeGen/empty-union.cpp`
C++ empty union counterpart where ABI rules require padding-backed storage, so CIR uses padded `!u8i` or `[16 x i8]` members. The file also checks a wrapper layout/global init path (`OuterWithEmpty`, `WrapEmpty`); the cited risk is querying alignment when a union’s “largest member” is effectively padding-only.

## `sources/llvm-project/clang/test/CIR/CodeGen/empty.cpp`
Ensures a declaration-only C++20 TU (concepts, templates, alias, using-shadow, deduction guide, static_assert) produces no emitted code. Its role is purely negative coverage: accidental eager emission is the failure mode.

## `sources/llvm-project/clang/test/CIR/CodeGen/enum.cpp`
Minimal enum lowering test showing enum constants become ordinary integer constants and that `using enum` name injection resolves correctly. The ABI angle is negligible; the study note is mostly semantic lookup and constant materialization.

## `sources/llvm-project/clang/test/CIR/CodeGen/expressions.cpp`
Tiny regression for parenthesized lvalue expressions: `(a) = 1` must still lower as a store to the parameter slot. This is a pure expression-category check with little ABI surface.

## `sources/llvm-project/clang/test/CIR/CodeGen/field-init-eh.cpp`
Constructor EH test where `Container` initializes a scalar field and then a non-trivial member before a potentially throwing body call. Important details are the byte-offset computation for `contained`, the `invoke`/landing-pad shape, and the unwind-time `Contained` destructor; risk is partial-construction cleanup correctness.

## `sources/llvm-project/clang/test/CIR/CodeGen/finegrain-bitfield-access.cpp`
Validates `-ffine-grained-bitfield-accesses`, which changes record storage decomposition and emits `cir.get_bitfield`/`cir.set_bitfield` against narrower storage units. Important symbols are `S1/S2/S3` and fields `f1..f5`; the ABI-sensitive risk is alignment and storage-unit partitioning, especially where some fields become direct byte/halfword loads/stores.

## `sources/llvm-project/clang/test/CIR/CodeGen/fixed-point-literal.c`
Checks frontend encoding of fixed-point literals under `-ffixed-point`, using exact scaled integer constants for `_Fract` and `_Accum` families, signed/unsigned and width variants. `_Sat` coverage is intentionally limited to type/alloca shape because CIR lacks `FixedPointCast`; that missing feature is the main visible gap.

## `sources/llvm-project/clang/test/CIR/CodeGen/fold-during-cg.c`
Confirms unary integer and floating-point folds happen during code generation, before CIR canonicalization, by checking for `cir.const` instead of `cir.not`, `cir.plus`, or `cir.minus`. The pre-canonicalization dump intentionally tolerates duplicate unused constants; risk is keeping overflow/truncation folding behavior aligned with C semantics and warning-suppressed test assumptions.
